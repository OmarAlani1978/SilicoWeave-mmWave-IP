# Block 03 — 77 GHz Power Amplifier on IHP SG13G2

> Status: Phase 1 block and first tape-out target. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Goal

A 76–81 GHz PA for the transmit branch of the tileable 1TX/1RX radar slice.

## Target specifications

| Parameter | Target | Note |
|---|---:|---|
| Frequency | 76–81 GHz | — |
| Saturated output power (Psat) | ≥+15 dBm typical | +17 dBm stretch |
| Output P1dB | ≥+12 dBm | — |
| PAE at peak | ≥15% | — |
| Power consumption when transmitting | <60 mW | — |
| Topology | 2- or 3-stage differential cascode | Capacitive stability enhancement under evaluation |
| Supply | 1.5 V | HBT breakdown review is mandatory |
| Temperature | −40 to +125 °C | Design target |

The architecture uses a 2- or 3-stage differential cascode with capacitive stability enhancement. The nominal 1.5 V supply requires careful assessment against the approximately 1.7 V BVCEO context of SG13G2 HBT use; device stress, mismatch, transient conditions, and extracted parasitics must be reviewed rather than inferred from DC supply alone.

## Benchmark context

The targets are deliberately below published higher-power demonstrations, including the [2023 130 nm SiGe 77 GHz PA reporting 19.1 dBm peak output](https://www.mdpi.com/2072-666X/14/12/2238) and [IBM Research's 77 GHz SiGe PA reporting 16 dBm saturated output](https://research.ibm.com/publications/a-high-gain-wideband-77ghz-sige-power-amplifier). Those publications are context, not direct SG13G2 correlation or a promise of equivalent results.

## Deliverables

Schematic and extracted-layout flow, AM/AM and AM/PM tests, P1dB/Psat/PAE/PVT results, stability and reliability review, and transmitter integration guidance.
