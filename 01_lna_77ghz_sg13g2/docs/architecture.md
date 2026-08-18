# Block 01 — 77 GHz LNA on SG13G2 — Architecture Decision

## 1. Problem statement

Block 01 is the first receiver stage for a 76–81 GHz automotive short-range radar transceiver slice. It must establish receiver noise and gain without relying on aggressive pre-layout claims. The block is designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) and is not currently qualified.

## 2. System and portfolio context

The initial slice is LNA → mixer → VGA/TIA → external ADC on RX, with a separate LO multiplier and PA on TX. The LNA interfaces to the Block 02 mixer and shares a unified 1.5 V RF/analog rail. It is a Phase 1 first-tape-out target alongside the PA and supporting blocks.

## 3. Working specification

| Parameter | Target | Verification boundary |
|---|---:|---|
| Frequency | 76–81 GHz | Extracted S-parameter and noise simulation required. |
| Gain (S21) | ≥16 dB | Across target band and PVT. |
| Noise figure | ≤5.0 dB typical | 4.5 dB is a stretch target, not a committed value. |
| Input P1dB | ≥−16 dBm | Representative source and load conditions required. |
| Power | <15 mW from 1.5 V | Includes bias network allocated to the LNA. |
| Temperature | −40 to +125 °C | Design target, not qualification evidence. |

Input/output match, reverse isolation, and stability limits will be set during architecture exploration and recorded with their source/load assumptions.

## 4. Baseline topology

The baseline is a dual-stage cascode with inductive emitter degeneration:

- Stage 1 uses a common-emitter input device with inductive emitter degeneration to make input match and NF trade-offs explicit.
- The gain path uses a cascode arrangement to improve reverse isolation and reduce sensitivity to output loading.
- Stage 2 completes gain allocation without moving to a third stage unless extracted results demonstrate that two stages cannot meet the target within the power limit.
- Resistive degeneration and a third gain stage are contingency options, not the starting point.

At 77 GHz, the degeneration inductance may be implemented partly by intentional interconnect. It must be EM-verified with pad, ground-return, and passive parasitics.

## 5. SG13G2 npn13G2 sizing considerations

The npn13G2 HBT offers useful fT/fmax margin for 77 GHz, but device sizing remains a layout-driven trade-off. Exploration shall sweep emitter area, finger count, ballast, current density, base resistance, collector loading, and interconnect geometry. The selection must consider NF, gain, stability, matching, breakdown margin, thermal behavior, and the quality factor of the surrounding passives.

The chosen bias point shall be justified from the PDK model and extracted network, including temperature and VDD ±10% sensitivity. No universal “optimum” current density is assumed.

## 6. Architecture gates

1. Compare the baseline against at least one alternate cascode/degeneration implementation under identical ports, bias budget, and PVT conditions.
2. Demonstrate extracted-band gain and NF trends across 76–81 GHz.
3. Check stability beyond the operating band, including supply and bias-network interaction.
4. Review input P1dB, reverse isolation, and sensitivity to passive Q/interconnect variation.
5. Promote only a documented candidate to layout-aware verification.

## 7. Locked decisions

- Operating band: 76–81 GHz.
- Target gain: ≥16 dB.
- NF target: ≤5.0 dB typical; 4.5 dB is stretch only.
- Baseline: dual-stage cascode with inductive emitter degeneration.
- Supply: 1.5 V unified RF/analog rail.
- Environmental design target: −40 to +125 °C.
