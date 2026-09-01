# Block 01 — 60 GHz Low-Noise Amplifier (LNA) on IHP SG13G2

**Status:** 🟡 Design starting · First headline block of the SilicoWeave mmWave IP portfolio.

**Revision note:** Updated to align market framing, tapeout route, and power target with SilicoWeave's commercial IP-licensing strategy and available process/precedent data. See "Basis for changes" at the end of this document.

## Goal

A silicon-proven, low-power 60 GHz LNA on IHP SG13G2 SiGe BiCMOS, targeting the underserved 60 GHz non-automotive niche — ISM-band presence/gesture sensing, in-cabin monitoring, industrial sensing, and short-range mmWave radar receivers — rather than the crowded 77/79 GHz automotive band or the more contested 5G FR2 / 802.11ad-ay mainstream markets. Positioned for fabless RF startups, research spinoffs, and niche instrumentation buyers, consistent with the portfolio roadmap.

## Target specifications (preliminary — to be refined during architecture phase)

| Parameter | Target | Stretch | Notes |
|---|---|---|---|
| Frequency | 57–66 GHz | 50–70 GHz | V-band core, with margin |
| Gain (S21) | > 18 dB | > 22 dB | Two-stage cascode candidate |
| Noise Figure | < 4.0 dB | < 3.0 dB | Cold-bias / inductive degeneration |
| S11, S22 | < −10 dB | < −15 dB | Across band |
| P1dB (input) | > −20 dBm | > −15 dBm | |
| IIP3 | > −10 dBm | > −5 dBm | |
| DC power | < 10 mW | < 6 mW | Two-stage/1.2–1.5V precedent exists at 9–12mW in 130nm SiGe at V-band (see references); <6mW stretch has no confirmed precedent found — genuine reach goal, not a demonstrated number |
| Supply | 1.5 V | 1.2 V | Single-rail; comfortably under npn13g2 BVCEO (1.4–1.6V) once split across a 2-device cascode — a bare single CE stage at 1.5V would sit uncomfortably close to that limit, which is part of why cascode is the right call here, not just gain/isolation |
| Stability | k > 1, B1 > 0 | Unconditional | All conditions |
| Area (active) | < 0.4 mm² | < 0.3 mm² | Excluding pads; conservative vs. published V-band core areas (~0.09mm² seen in comparable work) |

## Design plan (high level)

1. Architecture exploration — cascode vs CE-CB stack, single- vs two-stage, source/emitter degeneration choice.
2. Device sizing — npn13G2 HBT emitter length, current density for NF_min. *Order-of-magnitude figures (~0.2–0.3 mA/µm²) appear in general SiGe HBT literature; not yet confirmed against actual SG13G2 fT/NF-vs-Jc data. Treat as a starting point for simulation, not a settled input.*
3. Matching network synthesis — input (NF-optimal), inter-stage (gain), output (P1dB).
4. Schematic-level verification — S-parameter, NF, stability, P1dB, IIP3, PVT corners.
5. Layout — symmetric, EM-aware passives, ground rings, GSG pad ring.
6. Post-layout EM/parasitic verification — co-simulation with extracted passives.
7. Tape-out — EUROPRACTICE-brokered IHP SG13G2 **standard MPW** (closed-source, proprietary — *not* the free/open IHP OpenMPW community shuttle, which is funded for non-commercial/educational use and expects designs and results to be open-sourced). 2026 GDS deadlines: **May 5, Jul 27, Nov 6**. Standard price €7,300/mm², discounted €6,205/mm² (EU/listed-country academic institutions doing publicly-funded research, with an EUROPRACTICE membership — SilicoWeave should budget for standard pricing).

## Folder layout

- `schematics/` — xschem schematic files
- `layout/` — KLayout .gds / .oas files
- `testbenches/` — ngspice testbenches (SP, NF, P1dB, IIP3, PVT)
- `simulation_results/` — selected post-processed plots and data
- `measurements/` — silicon characterization data (post tape-out)
- `docs/` — design notes, datasheet draft, integration guide

## References

- IHP Open PDK documentation and example designs — github.com/IHP-GmbH/IHP-Open-PDK
- SG13G2 Process Specification Rev. 1.2 — device breakdown voltages, resistor sheet R/TC, MIM cap density
- Comparable 60 GHz / V-band SiGe BiCMOS LNA precedent (used to ground the power target above):
  - Two-stage cascode, 130nm SiGe HBT, covering the 802.11ad band (57.24–65.88GHz): 9.2mW @ 1.2V, NF 4.1–4.8dB, gain 20.19dB, IIP3 2dBm
  - Two-stage cascode, 130nm SiGe:C, 60GHz: 10.2mW (circuit core), NF 4.3dB (sim.), gain 21.14dB
  - Two-stage cascode, 60GHz: 12mW @ 1.5V, NF 3.5dB, gain 16.3dB, IIP3 −9dBm
  - For contrast — a confirmed IHP SG13G2 60GHz LNA exists but is 3-stage @ 3.3V and draws 43mW; not the right comparable for this 2-stage/low-voltage target
- GeMiC 2025 / IEEE RFIC papers on 130 nm SiGe BiCMOS V-band LNAs — specific citations still to be added during architecture phase
- IRDS 2024 Outside System Connectivity benchmark circuits

---

## Basis for changes (this revision)

1. **Tapeout route.** IHP's free/OpenMPW SG13G2 shuttle is funded by the German FMD-QNC public project for non-commercial use, submits via public GitHub PR, and expects open-sourced results — incompatible with a paid-license IP business. Switched to the standard paid EUROPRACTICE track. A cheaper "closed-source" discount tier also exists (€5,840/€4,964 per mm²) but runs through the same Open Silicon MPW Program Participation Agreement as the open-source track; terms not independently verified, so not used as the default here — worth checking directly if the cost difference matters enough to pursue.
2. **Market framing.** Reverted to the roadmap's original "underserved niche" positioning (60GHz sensing/gesture/in-cabin/industrial) instead of 5G FR2/802.11ad-ay, which pulls toward more contested, standards-body-driven markets the roadmap explicitly argued against competing in.
3. **DC power target.** Kept at <10mW/<6mW rather than loosened. Earlier caution was based on a 3-stage/3.3V SG13G2 precedent (43mW) — the wrong comparable. Better-matched precedent (2-stage cascode, 1.2–1.5V, V-band, 130nm SiGe) lands at 9.2–12mW across three independent published designs, which supports <10mW directly. <6mW stretch remains unconfirmed by anything found — kept as a stretch goal, not implied as demonstrated.
