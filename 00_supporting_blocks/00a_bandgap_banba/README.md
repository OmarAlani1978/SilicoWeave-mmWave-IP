# 00a · Banba Bandgap Reference

Precision voltage reference for SG13G2 and compatible SiGe BiCMOS designs. Banba topology chosen for its compatibility with low supply voltages and the availability of the IHP Analog Academy reference implementation.

Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Design targets

| Parameter | Target | Stretch |
|---|---:|---:|
| Reference output V_REF | 1.20 V ± 0.5% (post-trim) | ± 0.3% |
| Temperature coefficient | < 30 ppm/°C over −40 to +125 °C | < 20 ppm/°C |
| PSRR at DC | > 60 dB | > 70 dB |
| PSRR at 1 kHz | > 50 dB | > 60 dB |
| Line regulation | < 100 µV/V | < 50 µV/V |
| Supply current I_Q | < 15 µA | < 10 µA |
| Startup time | < 100 µs | < 50 µs |
| Trim range | ± 5% in 6-bit steps | — |
| Noise (100 Hz–100 kHz, integrated) | < 100 µV_RMS | < 50 µV_RMS |
| Supply range | 1.5–2.5 V | — |

## Topology

Banba bandgap ([Banba 1999, ISSCC](https://ieeexplore.ieee.org/document/766998)) — sums a scaled PTAT current and a scaled CTAT current into a resistor to produce a sub-1V reference, then scales up to 1.20 V through a matched resistor ratio. Rationale for choosing this over Brokaw or Widlar:

- Works at supply voltages below one V_BE (Brokaw does not)
- IHP Analog Academy provides a verified SG13G2 reference implementation
- Trim-friendly: reference voltage set by resistor ratio, not by transistor area matching
- Compact: no cascode amplifier required in the simplest variant

Reference implementation to be adapted: [IHP-AnalogAcademy · module_1_bandgap_reference](https://github.com/IHP-GmbH/IHP-AnalogAcademy/tree/main/modules/module_1_bandgap_reference).

## Deliverables for standalone licensing

- Schematic (Xschem `.sch`)
- Extracted netlist (post-layout)
- GDS layout (with pcell hierarchy preserved)
- PVT characterization report (TT/FF/SS/FS/SF × V_supply ± 10% × temperature)
- Monte Carlo report (≥ 200 samples: mismatch + process)
- Trim procedure and OTP programming guide
- FMEDA template (block-level failure modes and diagnostic coverage estimates)
- Application note: startup, layout do's and don'ts, decoupling recommendations
- Integration guide with 00b LDO

## Development phase

**Funding block F1 (see internal portfolio roadmap).** Target first MPW: 4-6 months from design start.

## References

- [Banba et al., "A CMOS Bandgap Reference Circuit with Sub-1-V Operation," JSSC 1999](https://ieeexplore.ieee.org/document/766998)
- [IHP Analog Academy — module_1_bandgap_reference](https://github.com/IHP-GmbH/IHP-AnalogAcademy/tree/main/modules/module_1_bandgap_reference)
- IHP SG13G2 PDK — HBT and MOS device models (see `tools_and_pdk_configs/`)
