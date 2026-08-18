# Block 01 — 77 GHz Low-Noise Amplifier (LNA) on IHP SG13G2

> Status: Phase 1 block and first tape-out target. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Goal

A 76–81 GHz receiver LNA for the 1TX/1RX automotive short-range radar slice.

## Target specifications

| Parameter | Target | Stretch / note |
|---|---:|---|
| Frequency | 76–81 GHz | — |
| Gain (S21) | ≥16 dB | — |
| Noise figure | ≤5.0 dB typical | 4.5 dB stretch |
| Input P1dB | ≥−16 dBm | — |
| Power consumption | <15 mW from 1.5 V | — |
| Temperature | −40 to +125 °C | Design target |

## Architecture

The baseline is a dual-stage cascode using inductive emitter degeneration. Stage 1 prioritizes input match and noise; the cascoded gain path prioritizes reverse isolation and stable gain. The exact npn13G2 sizing, current density, interconnect parasitics, and passive Q are to be selected from extracted simulations rather than assumed from schematic-only values.

## Deliverables

- xschem schematics and ngspice testbenches for S-parameters, NF, stability, compression, PVT, and Monte Carlo.
- KLayout layout and extracted verification plan.
- Silicon characterization data after MPW return.
- Integration notes for the mixer and top-level slice.

See [architecture decision](./docs/architecture.md) and [Phase 1 kickoff checklist](./docs/kickoff_checklist.md).
