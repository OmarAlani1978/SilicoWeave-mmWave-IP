# Block 02 — 77 GHz Quadrature Down-Mixer on IHP SG13G2

> Status: Phase 2 block. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Goal

A 76–81 GHz down-mixer for the receiver chain between the LNA and IF VGA/TIA. The baseline supports a quadrature receiver implementation; the final I/Q and filtering partition are top-level integration decisions.

## Target specifications

| Parameter | Target |
|---|---:|
| Architecture | Active double-balanced Gilbert cell baseline; passive resistive mixer alternate |
| Conversion gain | ≥6 dB |
| Noise figure | ≤12 dB DSB |
| LO drive power | ≤0 dBm |
| Input IP3 | ≥+2 dBm |
| Supply | 1.5 V |
| Temperature | −40 to +125 °C |

The active Gilbert-cell baseline prioritizes conversion gain and controllable IF drive. A passive resistive mixer remains an alternate if LO feedthrough, compression, or flicker/noise trade-offs make it preferable after extracted evaluation.

## Deliverables

Schematic, layout, PVT/Monte Carlo testbenches, LO/RF/IF isolation evidence, and integration guidance for the LNA, LO multiplier, VGA/TIA, and transceiver slice.
