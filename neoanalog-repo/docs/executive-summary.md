# NeoAnalog: Executive Summary
### A zero-frame receiver architecture for analog FPV · Concept status July 2026

**One sentence:** Nothing changes on the aircraft; every existing analog VTX works unchanged. A ground-side receiver combines both antenna signals coherently *before* demodulation, demodulates in software, and applies a causal line-based neural denoiser, delivering a guaranteed +3–6 dB SNR gain (~double usable range) at classic-analog latency.

## Why current receivers hit a ceiling
Every module on the market (rapidFIRE, TBS Fusion, SteadyView) merges *demodulated video*: fixed demodulator chips make hard decisions under noise and discard information before any merging happens. The merged picture can never be better than the better of the two inputs. This is a mathematical ceiling of the architecture, not of analog itself.

## The three mechanisms (each individually proven)
1. **Pre-demodulation MRC:** both antennas received on one phase-coherent 2-channel SDR front-end, combined at IQ level. Signal adds coherently, noise doesn't: the combined SNR equals the *sum* of the branches (Brennan 1959; standard in every cellular base station, never applied to FPV). Guaranteed +3–6 dB → roughly double range at equal transmit power.
2. **Software demodulation:** optimal filtering and noise-aware sync recovery on raw IQ samples, instead of fixed 2015-era silicon.
3. **Causal line-based neural denoiser:** FM noise decorrelates over time, scene content doesn't. A small recurrent network uses only already-received lines/fields. Structural latency ~250 µs. **Fail-open rule:** at low SNR the network fades out to honest analog snow, never hallucination, never blackout. Analog's graceful degradation is preserved 100%.

## Zero-frame principle & latency
No element in the chain ever waits for a complete frame. Everything streams line by line, from antenna to panel. Output is regenerated clean CVBS (NTSC optional), line-locked, into the AV input of a line-scanning goggle. **Target: ~9 ms total (8 ms analog half-frame baseline + <1 ms processing)**, indistinguishable from the best classic analog chain ever measured, with the MRC gain and enhanced image on top.

Two hard system requirements follow from recent community latency testing: the display must scan line-wise (target: Fatshark HDO2-class panels; modern framebuffer-based goggle screens add 10–30 ms and are excluded), and cameras must be from the verified zero-added-latency list (several popular analog cameras add 20–40 ms in default modes).

## Validation design
A TBS Fusion module remains installed in the same goggles as the built-in best-in-class reference (within ~0.5 dB/0.5 ms of top conventional modules): every flight is an A/B experiment on identical antennas and conditions. Latency is measured with the community-standard method (monitor cycle + slow-motion frame counting, half-frame metric), making all results directly comparable to published goggle datasets.

## Honest scope
Beats every fixed-demodulation analog receiver in the low-SNR regime (long range, bandos, multipath). Does **not** beat digital HD systems on absolute image quality at strong link: a denoiser cannot invent detail the channel never carried. The niche digital cannot occupy: grams and euros on the aircraft, continuous degradation instead of a cliff, and compatibility with fifteen years of existing transmitters.

## Status & plan
Documented concept, full exposé and phased engineering plan with milestone gates. Phase sequence: offline simulation (zero cost; must reproduce the theoretical +3 dB before any hardware purchase, ~1,000 € total BOM: bladeRF 2.0 micro + Jetson Orin Nano + used HDO2) → SDR demodulation → coherent MRC → NN enhancement → field validation (~7–8 months part-time) → optional FPGA streaming port for the sub-millisecond target (months 14–20). Open development, public repository, contributors credited.

**Contact:** Tim · GitHub: github.com/mtheead

*Attached: 01 Full exposé · 02 Planning concept with timeline, milestones and recruitment*
