# Block 06 — 38 GHz PLL/VCO on IHP SG13G2

> Status: Phase 3 block. This is the hardest and last RF block to integrate. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Goal

A 38.0–40.5 GHz FMCW-compatible fractional-N PLL/VCO that supplies the subharmonic LO source for local doubling to 76.0–81.0 GHz.

| Parameter | Target |
|---|---:|
| Output frequency | 38.0–40.5 GHz |
| Chirp modulation | FMCW-compatible fractional-N |
| Phase noise | ≤−90 dBc/Hz at 1 MHz offset, at output |
| Reference | External XO, 40–100 MHz |
| Supply | 1.5 V |
| Temperature | −40 to +125 °C |

The block includes VCO, fractional-N synthesis, divider, phase/frequency detector, charge-pump/interface choices, and LO-distribution interfaces. Early work uses behavioral loop models; final claims require transistor, extracted-passive, and integrated slice verification.

See the [38 GHz architecture decision](./docs/06_pll_vco_38ghz_architecture_decision.md).
