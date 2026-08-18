# Block 05 — Baseband VGA/TIA on IHP SG13G2

> Status: Phase 2 block. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Goal

An IF VGA/TIA between the down-mixer and an external ADC. It provides gain control for receiver dynamic-range management and a defined analog interface for the transceiver slice.

| Parameter | Target |
|---|---:|
| Bandwidth | 100 kHz to 15 MHz |
| Programmable gain | 10 dB to 50 dB |
| Gain control | 2 dB steps, digital control |
| Input-referred voltage-noise density | ≤8 nV/√Hz at maximum gain |
| Supply | 1.5 V unified RF/analog rail |
| Temperature | −40 to +125 °C |

The VGA/TIA uses the same 1.5 V rail as the RF blocks. It is not a 1.2 V sub-rail proposal. The ADC interface, filter order, output common mode, and calibration scheme remain top-level decisions.
