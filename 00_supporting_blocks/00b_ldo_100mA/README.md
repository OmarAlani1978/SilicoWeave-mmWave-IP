# 00b · 100 mA LDO Regulator

Low-dropout regulator paired with the 00a Banba bandgap. Together they form a standalone deliverable providing a regulated 1.5 V rail suitable for RF, analog, and mixed-signal loads.

Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Design targets

| Parameter | Target | Stretch |
|---|---:|---:|
| Output voltage V_OUT | 1.50 V ± 1% (adjustable option: 1.2–1.8 V) | ± 0.5% |
| Output current I_OUT (continuous) | 100 mA | 200 mA |
| Dropout at I_OUT_max | < 300 mV | < 200 mV |
| PSRR at 1 kHz | > 60 dB | > 70 dB |
| PSRR at 100 kHz | > 40 dB | > 50 dB |
| Load regulation | < 5 mV over 10–100 mA | < 2 mV |
| Line regulation | < 2 mV/V | < 1 mV/V |
| Quiescent current I_Q | < 50 µA at no load | < 30 µA |
| Load transient (0→100 mA, 1 µs edge) | < 50 mV excursion, < 5 µs settling | < 30 mV, < 3 µs |
| Output noise (10 Hz–100 kHz, integrated) | < 30 µV_RMS | < 15 µV_RMS |
| Startup time | < 200 µs | < 100 µs |
| Input supply range | 1.8–3.3 V | — |
| Compensation | Internal + optional external C_OUT | — |

## Topology

Error-amplifier + PMOS pass device, compensated for stability with 1–10 µF external ceramic capacitor (typical). Internal soft-start ramps V_OUT to prevent inrush. Sleep/enable pin for low-power modes.

Trade-off note: PMOS pass device chosen over NMOS to avoid the need for a charge pump above V_IN — important for a single-die integration path.

## Deliverables for standalone licensing

- Schematic (Xschem `.sch`)
- Extracted netlist (post-layout)
- GDS layout
- Stability analysis: loop gain and phase margin across C_OUT (1–100 µF), I_LOAD (0–200 mA), temperature
- PVT characterization report
- Load and line transient waveforms across PVT
- Application note: capacitor selection, layout for load transient integrity, thermal considerations
- Integration guide with 00a bandgap

## Development phase

**Funding block F1 (bundled with 00a).** Design in parallel with 00a; shared MPW slot.

## References

- IHP SG13G2 PDK — MOS device models with body-tied PMOS options
- [Rincon-Mora, "Analog IC Design with Low-Dropout Regulators," McGraw-Hill 2009](https://www.mheducation.com/) — textbook reference for LDO design methodology
