# NeoAnalog, Planning Concept
## Timeline · Milestones · Expert Recruitment


## 1. Purpose of this document

This is the *pre-hardware* planning concept: what happens before and around the build, how long each stage takes, what each milestone must prove, and, critically, how the missing expertise gets recruited. Guiding principle: **spend time and community before spending money.** No hardware is ordered until the offline simulation has earned it.

## 2. Overall timeline at a glance

```
Month:    1     2     3     4     5     6     7     8    ...   14–20
        ┌─────┬─────┬───────────┬─────┬───────────┬─────┐   ┌────────┐
        │PLAN │ P0  │  Phase 1  │ P2  │  Phase 3  │ P4? │...│Phase 4 │
        │+SIM │rig  │ SDR demod │ MRC │ NN enhance│gate │   │ FPGA   │
        └─────┴─────┴───────────┴─────┴───────────┴─────┘   └────────┘
        └── no money spent ──┘└──────── ~910 € hardware ────┘
Recruitment runs in parallel across the entire timeline (see §5)
```

- **Working receiver in the field: ~ month 7–8**
- **Sub-millisecond FPGA system: month 14–20** (heavily dependent on recruitment success)
- Buffer honesty: all durations assume ~2 focused days/week alongside night-shift schedule and parallel projects. Phase 1 carries the widest variance (±6 weeks).

## 3. The planning phase in detail (weeks 1–6)

**Week 1, Foundation.** Finalize exposé (done). Set up repository (GitHub) with the exposé, build plan, and an open issues board, the project must be publicly referenceable from day one, because recruitment (§5) depends on having something concrete to point at. Set up local toolchain: GNU Radio, Python/NumPy/SciPy, PyTorch. Zero hardware needed.

**Weeks 2–3, Literature sprint.** Three targeted tracks, not open-ended reading: (a) software composite-video decoding, study the ld-decode ecosystem's sync-separation and chroma-decoding approaches; (b) diversity combining, re-derive the MRC SNR result once by hand until it is *owned*, not quoted; (c) causal/recurrent video denoising, read 2–3 key papers, note architecture patterns that survive line-level causality. Output: a 2-page technical notes file per track, committed to the repo (these become recruitment material, experts engage with people who show their homework).

**Weeks 4–5, Offline simulation (the heart of the planning phase).** Build in Python, no hardware:
1. Synthetic CVBS generator (test patterns + real DVR footage encoded to CVBS)
2. FM modulation + channel model (AWGN, two-ray multipath, phase offset between two virtual antennas)
3. Software FM demodulator + sync separation
4. MRC combiner across the two virtual antenna streams

**The simulation must answer one question: does my MRC implementation deliver the theoretical +3 dB?** If yes, the core mechanism is validated and hardware money is justified. If no, the bug is found for free, on the desk, in minutes per iteration.

**Week 6, Decision gate M-PLAN.** Review simulation results, review community feedback gathered in parallel, finalize the BOM. **Milestone M-PLAN: go/no-go on ordering the bladeRF + Jetson (~910 €).** A "no-go" is a legitimate outcome: it means the simulation surfaced a conceptual problem cheaply, which is the entire point of planning.

## 4. Milestone table (full project)

| ID | Milestone | Proof required | Target |
|----|-----------|---------------|--------|
| M-PLAN | Simulation validates MRC; buy decision | +3 dB in sim; BOM final | Week 6 |
| M0 | Measurement rig + baseline | Reproducible latency & quality protocol vs. RX5808 | Month 2 |
| M1 | Live SDR demodulation | Real-time picture, quality ≥ reference receiver | Month 4–4.5 |
| M2 | Coherent MRC on air | +3 dB measured in multipath scenario, A/B DVR | Month 5.5 |
| M3 | NN enhancement live | SSIM gain, no hallucination at low SNR, fail-open verified | Month 7–7.5 |
| M4 | Field-ready system | Full flight day on NeoAnalog feed vs. Fusion reference | Month 8 |
| M-GATE | Phase-4 decision | FPGA partner secured OR HDL self-study plan accepted | Month 8 |
| M5 | FPGA streaming port | < 1 ms added latency, glass-to-glass measured | Month 14–20 |

Every milestone produces a committed artifact (report, plots, DVR clips) in the public repo. The project is pausable after any milestone without loss.

## 5. Expert recruitment (runs in parallel, months 1–8)

### 5.1 Who is needed, when, and how critically

| Profile | Needed for | Criticality | When to secure |
|---------|-----------|-------------|----------------|
| **FPGA/HDL engineer** | Phase 4 port; FPGA-aware design review from Phase 1 | High, Phase 4 is 2x slower solo | Advisory: now. Active: by M-GATE |
| **DSP/SDR practitioner** | Demod & sync recovery under noise (Phase 1), PLL tracking (Phase 2) | Medium, shortcuts months of trial and error | Months 1–3 |
| **ML engineer (video/edge)** | Causal NN architecture, INT8 quantization (Phase 3) | Medium | Months 4–6 |
| **Analog-FPV veteran pilots** | Field testing, A/B judgment, realistic use cases | Low individually, high in aggregate | Continuous |
| **ld-decode community contact** | CVBS decoding pitfalls | Nice-to-have | Months 1–3 |

### 5.2 Where to find them

- **FPV Discords (international):** already in motion, the FPGA question in the channel is lead #1. FPV communities are unusually dense with embedded/RF engineers flying as a hobby.
- **ld-decode / vhs-decode community (GitHub, Discord):** the world's concentration of software-CVBS expertise. Approach with a specific technical question, never a general pitch.
- **GNU Radio community (mailing list, chat, annual conference):** SDR practitioners who enjoy exactly this class of problem.
- **r/rfelectronics, r/FPGA, r/DSP:** post the exposé link with one concrete question per post, concrete questions get expert answers, pitches get ignored.
- **Local: university RF/communications chairs (Aachen, Duisburg-Essen, Dortmund are all nearby):** a well-scoped hobby project with a public repo is exactly what professors hand to students as thesis topics. One email per chair, exposé attached, question: "would this suit a Bachelor/Master thesis?", this is the highest-leverage single email in the whole plan.
- **Hackerspaces/Chaos-community (e.g., local CCC-affiliated spaces):** SDR talent density is high; a 15-minute lightning talk about the project recruits better than any forum post.

### 5.3 How to recruit (method)

1. **Show homework first.** The public repo with exposé, technical notes, and simulation results is the credibility anchor. Experts invest in projects that have already invested in themselves.
2. **Ask specific, bounded questions.** Not "who wants to join?" but "does this sync-separation approach survive 10 dB SNR? Here's my sim." Specific questions are answerable in ten minutes and pull people in.
3. **Offer clear, small roles.** "Advisory review of the architecture, one evening" is acceptable; "join my project" is a commitment nobody makes to a stranger. Roles can grow.
4. **Radical transparency about competence.** The "I'm not from this field, but I think outside the box, let's think together" framing already deployed in Discord is the recruitment message. It filters for collaborators and repels nobody worth having.
5. **Credit visibly.** Contributors named in the repo and any future publication from day one. In hobby-research, credit is the currency.
6. **One channel, one log.** All findings flow back to the repo issues board so knowledge accumulates in one place, recruits join a *project*, not a chat history.

### 5.4 Recruitment milestones

| ID | Target | Deadline |
|----|--------|----------|
| R1 | First technical advisory conversation completed (any profile) | Week 4 |
| R2 | DSP/SDR contact reviewing Phase-1 approach | Month 2 |
| R3 | Thesis inquiry sent to ≥3 university chairs | Month 2 |
| R4 | FPGA partner: advisory confirmed | Month 3 |
| R5 | ML contact for Phase-3 architecture review | Month 5 |
| R6 | FPGA partner: active commitment or documented solo plan (feeds M-GATE) | Month 8 |

## 6. Risk-adjusted honesty

The single biggest schedule risk is **Phase 1** (real-time CVBS decoding under noise): planned 1.5–2.5 months, worst case double. The single biggest project risk is **Phase 4 without a partner**: solo HDL from zero pushes the endgame toward 20+ months. Both risks are why recruitment is not an afterthought in this plan but a parallel workstream with its own milestones, the plan treats *people* as a component to be sourced, with the same seriousness as the BOM.

---

*NeoAnalog, plan the people as carefully as the parts.*
