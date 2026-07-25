# NeoAnalog

**A zero-frame receiver architecture for analog FPV.**

Nothing changes on the aircraft. Every existing analog VTX works unchanged, including a 1 g whoop VTX from ten years ago. All the intelligence moves to the ground: a phase-coherent two-channel SDR combines both antenna signals at IQ level *before* demodulation (maximum ratio combining), demodulates in software, and applies a causal, line-based neural denoiser. Output is clean regenerated CVBS into any line-scanning analog goggle.

**Target: a guaranteed +3 to 6 dB SNR gain (roughly double usable range) at classic analog latency (~9 ms total).**

## Why current receivers hit a ceiling

Every module on the market (rapidFIRE, TBS Fusion, SteadyView) merges *demodulated video*. Fixed demodulator chips make hard decisions under noise and discard information before any merging happens. The merged picture can never be better than the better of the two inputs. That is a mathematical ceiling of the architecture, not of analog itself.

NeoAnalog moves the combining below that ceiling. Signal adds coherently, noise doesn't: the combined SNR is the sum of both branches (Brennan 1959, standard in every cellular base station, never applied to FPV).

## Core principles

- **Zero-frame:** no element in the chain ever waits for a complete frame. Everything streams line by line, from antenna to panel. No framebuffer exists anywhere in the system.
- **Fail-open:** at low SNR the neural enhancement fades out to honest analog snow. Never hallucination, never a black screen. Analog's graceful degradation is preserved 100%.
- **Compatibility:** fifteen years of existing analog transmitters work unchanged.

## Documents

| Document | Content |
|---|---|
| [Executive Summary](docs/executive-summary.md) | One page. The whole argument. |
| [Exposé](docs/expose.md) | Full technical case: the three mechanisms, zero-frame principle, validation design, honest risk register. |
| [Planning Concept](docs/planning-concept.md) | Timeline, milestone gates, expert recruitment strategy. |

## Status

**Concept and planning stage.** No prototype yet, and that is deliberate: the first milestone is an offline simulation (Python, zero hardware cost) that must reproduce the theoretical +3 dB MRC gain before any hardware is purchased. See the planning concept for the full milestone table.

- [x] Exposé and phased engineering plan
- [x] Planning concept with timeline and recruitment strategy
- [ ] Offline simulation: CVBS generator, FM channel model, software demod, MRC combiner (in progress, `sim/`)
- [ ] M-PLAN gate: simulation validates +3 dB, hardware buy decision
- [ ] Phase 0: measurement rig and baseline (community-standard latency protocol)
- [ ] Phase 1: live SDR demodulation
- [ ] Phase 2: coherent MRC on air
- [ ] Phase 3: neural enhancement, fail-open verified
- [ ] Phase 4: field-ready system vs. TBS Fusion reference
- [ ] Phase 5 (optional): FPGA streaming port, sub-millisecond processing

## Contributing

This project is developed openly and is explicitly looking for collaborators. I am the concept and coordination person, not an RF engineer, and the plan treats people as carefully as parts. Especially welcome:

- **DSP / SDR practitioners** (demodulation and sync recovery under noise, PLL tracking)
- **FPGA / HDL engineers** (Phase 5 streaming port, FPGA-aware design review from day one)
- **ML engineers** (causal line-based network architecture, INT8 quantization)
- **Analog FPV pilots** (field testing, A/B judgment)
- Anyone from the ld-decode / vhs-decode world (software CVBS decoding pitfalls)

Open an issue with a specific question or objection. Brutal technical criticism is explicitly invited: if this concept has a flaw, finding it early is the cheapest possible outcome.

All contributors are credited, in this repository and in anything that grows out of it.

## License and attribution

Documentation: CC BY 4.0. Code: MIT. Build it, sell it, improve it. The single condition is attribution: name the origin ("based on the NeoAnalog concept by Tim, github.com/mtheead").

## Contact

Tim · GitHub: [mtheead](https://github.com/mtheead)

*The obstacle was never physics. Nobody had built it yet.*
