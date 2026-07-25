# NeoAnalog
## A Zero-Frame Receiver Architecture for Analog FPV
### Research Exposé

## 1. Abstract

Analog FPV video was never pushed to its physical limits. It was abandoned at the limits of its *1950s encoding conventions*. NeoAnalog is a receiver-side architecture that extracts substantially more image quality, range, and robustness from unmodified, existing analog video transmitters. Nothing on the aircraft changes. The receiver replaces fixed-function analog demodulator chips with a coherent two-channel software-defined pipeline, adds maximum-ratio combining (MRC) before demodulation, and applies a causal, line-based neural enhancement stage. The entire chain is designed as a *stream*, no framebuffer exists anywhere in the system, which bounds added latency below one millisecond. Output is regenerated clean composite video (CVBS), fed into any standard analog goggle via AV input. A TBS Fusion module in the same goggles serves as the built-in best-in-class reference receiver for rigorous A/B validation.

## 2. Why this must work, the physical argument

The claim rests on three independent, individually proven mechanisms. None is speculative; only their combination for FPV is new.

**(a) Conventional receivers discard information.** A fixed analog demodulator (RX5808-class, and by extension every module built on such chips, including rapidFIRE and Fusion) makes hard decisions at the RF stage and throws away everything else. The information-theoretic content of the received waveform is strictly greater than what a fixed FM discriminator extracts under noise. A software-defined receiver operating on raw IQ samples can apply optimal filtering, adaptive deemphasis, and noise-aware sync recovery. This is not a hope. It is the entire premise of modern communications engineering, deployed everywhere except hobby FPV.

**(b) Coherent combining beats video-level fusion, and does so mathematically.** Today's best modules (rapidFIRE, Fusion V2) fuse two *already demodulated* video signals: they can only select the less-degraded of two pictures, line by line. MRC combines the two antenna signals *before* demodulation, phase-aligned and SNR-weighted. Signal components add coherently; uncorrelated noise adds incoherently. The combined SNR equals the *sum* of the branch SNRs, a guaranteed +3 dB with equal branches, and more when branches differ, which translates directly into visible picture quality and usable range (~+40–100% range at equal transmit power). This is textbook diversity theory (Brennan, 1959), used in every cellular base station on earth. It has simply never been applied to FPV, because it requires two phase-coherent receive chains sharing one clock, impossible with discrete analog chips, trivial with a 2-channel SDR.

**(c) Temporal noise is separable from signal, by causal inference.** Analog FM noise is uncorrelated frame-to-frame; scene content is strongly correlated. A recurrent neural network exploiting *past* fields only (strictly causal) can therefore suppress noise and reconstruct edges without ever waiting for future data. Video denoising research demonstrates this conclusively; the only novelty here is enforcing line-level causality so that the network adds microseconds, not milliseconds.

If (a), (b), and (c) each hold, and each is established engineering, then the system outperforms any fixed-demodulation receiver at the signal-to-noise limit. The open questions are implementation questions, not feasibility questions.

## 3. The zero-frame principle

The architecture's single governing rule: **no element may ever wait for a complete frame.** Frames are a digital-era convention; an analog signal is a continuous stream, and processing it as a stream is its native form.

- **Demodulation:** sample-wise phase discrimination in the time domain (causal filters, no block FFT). Latency: tens of samples.
- **MRC:** continuous phase tracking (PLL-style) between the two coherent channels; weights update at ≥1 kHz. Latency: negligible.
- **Neural enhancement:** a causal, line-based recurrent network. Receptive field: the current line, a few *already received* lines, plus recurrent state carrying prior fields. One video line = 64 µs; a 4-line receptive field bounds structural latency at ~256 µs. Compute per line must simply stay below 64 µs, then the network is latency-free *in the stream*.
- **Output:** regenerated clean CVBS, line-locked to the incoming signal. Because the target goggles accept analog AV input, the output stage is natively line-synchronous. No framebuffer, no HDMI scan-out conversion, no display-side buffering added by us.

**Total added latency target: < 1 ms** (design goal ~0.5 ms). The system is latency-indistinguishable from a conventional analog module while carrying the MRC gain and the enhanced image.

**Fail-open safety rule (non-negotiable):** the enhancement stage blends toward the raw demodulated feed as SNR drops. The network must never hallucinate structure where a pilot expects a concrete edge. Graceful degradation, analog's defining virtue, is preserved end to end: strong signal yields a clean, sharpened picture; weak signal yields honest analog noise, never a black screen.

## 4. System architecture (with TBS Fusion integration)

```
[Aircraft: any analog VTX, unmodified, 25 mW, even a 1 g whoop VTX]
        |
        |  5.8 GHz FM (CVBS)
        v
  Ant A (patch) ─► LNA ─► RX1 ┐   2-channel coherent front-end
  Ant B (omni)  ─► LNA ─► RX2 ┘   (shared clock, MRC prerequisite)
                        |
                        v
   Streaming pipeline (Phase 1–3: SDR+GPU / Phase 4: FPGA)
     • sample-wise FM demodulation
     • coherent MRC combining (pre-demodulation)
     • causal line-based NN enhancement (fail-open)
     • CVBS regeneration, line-locked
                        |
                        v            ┌──────────────────────────┐
        AV-in (CVBS) ───────────────►│  Analog goggles           │
                                     │  with TBS Fusion module   │
        (reference path) Fusion RX ─►│  = built-in A/B reference │
                                     └──────────────────────────┘
```

The Fusion is not replaced. It is *instrumented*. The pilot switches between the Fusion's own reception (best conventional receiver available) and the NeoAnalog AV feed. Every flight is a controlled experiment; every improvement claim is verifiable in seconds, in the field, on identical antenna positions and identical signal conditions.

## 5. Realistic assessment

**What this will beat:** every fixed-demodulation analog receiver, including rapidFIRE and Fusion, specifically in the low-SNR regime, long range, bandos, heavy multipath, where MRC's coherent gain and temporal denoising extract a flyable picture from what is otherwise noise. At strong signal, the NN yields a visibly cleaner, sharper image than 800TVL analog normally shows.

**What this will not beat:** digital HD systems (HDZero, DJI O4) on absolute image quality with a strong link. A neural network removes noise and reconstructs edges; it cannot invent detail the analog channel never carried. NeoAnalog's niche is precisely the envelope digital cannot occupy: minimal airborne hardware (grams, euros), continuous degradation instead of a cliff, and full compatibility with fifteen years of existing transmitters.

**Honest risk register:**
1. *Real-time CVBS decoding under noise* (sync separation when the signal is dirty), the highest-friction engineering task. Mitigation: proven concepts exist in the software-decoding community (VHS archival ecosystem, ld-decode lineage); offline validation precedes real-time porting.
2. *MRC phase-tracking dynamics*, a moving quad changes multipath geometry fast; the tracker must converge in <1 ms. Standard PLL engineering, but it must be done carefully.
3. *Line-causal NN quality ceiling*, restricting the receptive field costs some quality versus frame-based networks. Temporal recurrence recovers most of it; the exact gap is an empirical question and one of the project's genuinely open research results.
4. *Phase-4 FPGA effort*, a different discipline than Python. This is why the roadmap proves all algorithms on convenient hardware first.

## 6. Can one person actually build this?

Yes. With time, in stages, and that is the point of the phase structure. Required profile: solid electronics/soldering, Linux comfort, Python, willingness to learn DSP incrementally. Phases 0–3 (measurement rig, SDR demodulation, MRC, NN enhancement on SDR+GPU hardware, where latency is *allowed* because only function is being proven) are a realistic 4–6 months of consistent hobby time at ~1000 € hardware cost, with a working, field-usable enhanced receiver as the outcome. Phase 4 (the sub-millisecond FPGA streaming implementation) is a second, harder project of 6–12 months, but it optimizes a system already proven to work, which is the only sane order. Nothing requires custom silicon, exotic parts, or budgets beyond hobbyist scale. The plan's core de-risking device is the Fusion reference path: at every milestone, the claim "better than the best existing module" is directly measurable, not asserted.

## 7. Beyond: the research horizon

The SDR receiver is not an endpoint but a platform. Once the receive side is software, the transmit side becomes negotiable: wider FM deviation, Y/C-separated subcarriers (S-Video over the air), and ultimately linear joint source-channel coding (SoftCast-class schemes), HD resolution with analog-style continuous degradation, dissolving the analog/digital dichotomy itself. That is paper-and-startup territory; it begins as an offline simulation and only touches hardware when the simulation earns it.

---

*NeoAnalog, the obstacle was never physics; nobody had built it yet.*
