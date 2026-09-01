# Block 01 — 60 GHz LNA on SG13G2 — Architecture Decision

## 1. Problem statement

Block 01 targets a compact 60 GHz low-noise amplifier in IHP's SG13G2 SiGe BiCMOS process as the first element in a three-block V-band receive front-end reference: LNA, low-power mmWave VCO with PLL hooks, and PA driver with power detection.

The primary objective of this document is to lock the working specification and the short list of architectural options before any schematic skeleton is created. Once approved, this decision record governs Block 01 schematic capture, layout, and documentation.

## 2. System and portfolio context

The three initial SilicoWeave mmWave IP blocks are planned as:

- Block 01 — 60 GHz LNA on SG13G2.
- Block 02 — low-power mmWave VCO with PLL-friendly hooks.
- Block 03 — PA driver with integrated or companion power-detect path.

These blocks are intended to be packaged and sold together as a V-band receive-front-end reference platform rather than as isolated IP fragments. That drives Block 01’s requirements: its band, gain, noise, and power targets must leave headroom and compatibility for Blocks 02 and 03, not just look good in isolation.

For the first portfolio iteration, the reference band is the unlicensed 60 GHz range used for short-range wireless and radar-style front-ends — targeting the underserved 60 GHz non-automotive niche (ISM-band presence/gesture sensing, in-cabin monitoring, industrial sensing) rather than the crowded 77/79 GHz automotive band or the more contested 5G FR2 / 802.11ad-ay mainstream markets.

## 3. Working specification for Block 01

### 3.1 Frequency band

- **Guaranteed operating band:** 57–66 GHz.
- **Stretch band (non-guaranteed):** usable performance up to ~70 GHz.

This framing is more commercially credible than a flat “60–80 GHz” claim, which would compound complexity for the VCO and PA driver without delivering proportionate value on first silicon.

### 3.2 Electrical targets at 60 GHz

These numbers are kept identical to the Block 01 README so the two documents never drift apart.

| Parameter | Target | Stretch | Notes |
|---|---:|---:|---|
| Gain (S21) | > 18 dB | > 22 dB | Two-stage cascode candidate |
| Noise figure | < 4.0 dB | < 3.0 dB | Cold-bias / inductive degeneration |
| DC power | < 10 mW | < 6 mW | Two-stage/1.2–1.5V precedent exists at 9–12mW in 130nm SiGe at V-band; <6mW stretch has no confirmed precedent found |
| Input match (S11) | ≤ −10 dB | ≤ −15 dB | Over 57–66 GHz with 50 ohm source |
| Output match (S22) | ≤ −10 dB | ≤ −15 dB | Over 57–66 GHz into 50 ohm or representative next-stage load |
| Stability (K, B1) | K > 1, B1 > 0 | Unconditional | From ~1 GHz to at least 100 GHz |
| Linearity (IIP3) | > −10 dBm | > −5 dBm | Adequate for a practical RX front-end |
| Input P1dB | > −20 dBm | > −15 dBm | Typical LNA-class large-signal target |
| Supply | 1.5 V | 1.2 V | Comfortably under npn13g2 BVCEO (1.4–1.6V) once split across a 2-device cascode |
| Area (active) | < 0.4 mm² | < 0.3 mm² | Excluding pads |

These numbers are tuned to favor first-pass success and reuse inside a modest-power RX chain rather than headline-grabbing standalone performance.

## 4. Architecture options

### 4.1 Technology and device style

SG13G2 is a 0.13 um SiGe BiCMOS technology with HBTs suitable for compact V-band gain blocks. For Block 01, the RF signal path uses HBT devices, while MOS devices may be used in biasing and control where helpful.

### 4.2 Candidate topology families

For the first pass, architecture exploration focuses on two-stage HBT LNAs, with a possible escalation to three stages only if post-layout results cannot meet the gain target within the power budget.

| ID | Stage 1 | Stage 2 | Degeneration | Rationale |
|---|---|---|---|---|
| A | CE | CE | None | Simplest two-stage chain, maximizes raw gain but gives weak control of input match and NF. |
| B | CE | CE-CB cascode | None | Adds reverse isolation and bandwidth via a cascode second stage. |
| C | CE | CE | Inductive emitter degeneration in stage 1 | Prioritizes NF and input match while keeping stage 2 simple. |
| D | CE | CE-CB cascode | Inductive emitter degeneration in stage 1 | Baseline candidate: stage 1 for NF/match, stage 2 for gain/isolation. |

### 4.3 Degeneration strategy

At 60 GHz, emitter degeneration is often realized with very small inductors and intentional interconnect segments whose EM behavior must be verified, not assumed from ideal low-frequency models.

For Block 01, the default strategy is:

- Use **inductive emitter degeneration in stage 1**.
- Avoid resistive degeneration in stage 1 unless late-stage stability issues demand it.
- Keep stage 2 without degeneration initially and revisit only if stability or linearity require adjustment.

## 5. Recommended baseline architecture

The recommended baseline architecture for Block 01 is **Topology D**:

- Two HBT stages.
- Stage 1: common-emitter with inductive emitter degeneration, tuned for simultaneous noise and input match around 60 GHz.
- Stage 2: CE-CB cascode, tuned for additional gain and improved reverse isolation.

Three-stage designs are deliberately kept in reserve. If post-layout simulations indicate that a two-stage implementation cannot deliver at least about 18 dB gain at 60 GHz within the 10 mW power ceiling, a third stage may be introduced with a clear design-change note documenting the trade-offs.

## 6. Decision criteria and gates

Before any transistor-level schematic is promoted beyond exploratory benches, the following criteria and gates apply:

1. **Spec alignment.** For each candidate topology family (A–D), pre-layout simulations with realistic passives must report:
   - Gain ≥ 18 dB at 60 GHz target and ≥ 22 dB stretch.
   - NF ≤ 4.0 dB at 60 GHz target and ≤ 3.0 dB stretch.
   - DC power ≤ 10 mW target and ≤ 6 mW stretch.

2. **Stability.** All candidates must show unconditional stability from about 1 GHz to at least 100 GHz, with particular attention to the second stage for cascode variants.

3. **Robust matching.** Input and output matches must reach at least -10 dB over 57–66 GHz under the same source/load assumptions for all candidates.

4. **Sensitivity to parasitics.** Each candidate must be checked for sensitivity to realistic passive Q and interconnect parasitics.

5. **Architecture-first discipline.** No full schematic hierarchy is to be built for more than one topology family until a comparison, based on the same bias budget and source/load conditions, is captured in writing in this document or an attached architecture-exploration note.

## 7. Integration assumptions for Blocks 02 and 03

The Block 01 LNA is designed under the assumption that it will be followed by:

- A low-power mmWave VCO with PLL hooks covering the same 57–66 GHz band for RX LO generation or nearby bands with simple frequency planning.
- A PA driver or power-detect block that can reuse the same bias infrastructure and RF interface conventions.

Targeting a clean 57–66 GHz band with usable performance up to about 70 GHz allows all three blocks to share a single V-band RX front-end story without overextending the first silicon revision into 80 GHz claims.

## 8. Summary of locked decisions

- Block 01’s **formal operating band** is 57–66 GHz, with usable performance targeted up to about 70 GHz.
- The **spec targets at 60 GHz** are > 18 dB gain, < 4.0 dB NF, and < 10 mW power, with stretch goals of > 22 dB gain, < 3.0 dB NF, and < 6 mW power.
- The **baseline architecture** is a two-stage HBT LNA using a CE first stage with inductive emitter degeneration and a CE-CB cascode second stage.
- Three-stage topologies are reserved as contingency if two stages cannot meet gain within the power ceiling after realistic extraction.
- Architecture exploration will compare four topology families (A–D) under identical assumptions before any one topology becomes the schematic baseline.
- Tapeout target is the EUROPRACTICE-brokered IHP SG13G2 standard MPW (paid, closed-source route), matching the README's revised commercial-IP tapeout decision — not the free/open IHP OpenMPW community shuttle.

## 9. Revision history

**Rev 2 (current).** Three changes were made after the initial draft, based on process/precedent data and SilicoWeave's commercial IP-licensing strategy:

1. **Tapeout route.** IHP's free/OpenMPW SG13G2 shuttle is funded by the German FMD-QNC public project for non-commercial use, submits via public GitHub PR, and expects open-sourced results — incompatible with a paid-license IP business. Switched to the standard paid EUROPRACTICE track (see Section 8). A cheaper "closed-source" discount tier also exists (€5,840/€4,964 per mm²) but runs through the same Open Silicon MPW Program Participation Agreement as the open-source track; terms not independently verified, so not used as the default here — worth checking directly if the cost difference matters enough to pursue.
2. **Market framing.** Reverted to the roadmap's original "underserved niche" positioning (60GHz sensing/gesture/in-cabin/industrial) instead of 5G FR2/802.11ad-ay, which pulls toward more contested, standards-body-driven markets the roadmap explicitly argued against competing in.
3. **DC power target.** Kept at <10mW/<6mW rather than loosened. Earlier caution was based on a 3-stage/3.3V SG13G2 precedent (43mW) — the wrong comparable. Better-matched precedent (2-stage cascode, 1.2–1.5V, V-band, 130nm SiGe) lands at 9.2–12mW across three independent published designs, which supports <10mW directly. <6mW stretch remains unconfirmed by anything found — kept as a stretch goal, not implied as demonstrated.
