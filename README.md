# SilicoWeave 77 GHz Automotive Radar Transceiver Slice (SG13G2)

> Status: R&D program. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

SilicoWeave is developing a 77 GHz automotive short-range radar receiver front-end and 1TX/1RX transceiver slice on IHP SG13G2 SiGe BiCMOS. The slice is intended to tile into MIMO radar arrays rather than present a complete radar SoC. IHP Frankfurt/Oder provides an EU-based BiCMOS foundry route with automotive-relevant supply, while the open SG13G2 PDK supports reproducible early design work.

## Blocks

| # | Folder | Role | Design target |
|---|---|---|---|
| 00 | [00_supporting_blocks](./00_supporting_blocks/) | Bandgap, bias, SPI/OTP and trim infrastructure | AEC-Q100 Grade 1 design target |
| 01 | [01_lna_77ghz_sg13g2](./01_lna_77ghz_sg13g2/) | 76–81 GHz receiver LNA | AEC-Q100 Grade 1 design target |
| 02 | [02_mixer_77ghz_sg13g2](./02_mixer_77ghz_sg13g2/) | Quadrature down-mixer | AEC-Q100 Grade 1 design target |
| 03 | [03_pa_77ghz_sg13g2](./03_pa_77ghz_sg13g2/) | 76–81 GHz transmit PA | AEC-Q100 Grade 1 design target |
| 04 | [04_lo_multiplier_sg13g2](./04_lo_multiplier_sg13g2/) | 38.5→77 GHz LO doubler | AEC-Q100 Grade 1 design target |
| 05 | [05_baseband_vga_sg13g2](./05_baseband_vga_sg13g2/) | IF VGA / TIA interface | AEC-Q100 Grade 1 design target |
| 06 | [06_pll_vco_38ghz_sg13g2](./06_pll_vco_38ghz_sg13g2/) | 38.0–40.5 GHz fractional-N PLL/VCO | AEC-Q100 Grade 1 design target |
| 07 | [07_transceiver_slice_top](./07_transceiver_slice_top/) | Integrated 1TX/1RX slice for MIMO tiling | AEC-Q100 Grade 1 design target |
| 08 | [08_esd_and_reliability](./08_esd_and_reliability/) | ESD, latch-up, EM and PVT evidence | Cross-cutting design target |

Each block uses `docs/`, `layout/`, `measurements/`, `schematics/`, `simulation_results/`, and `testbenches/` subfolders. Shared flow configuration is in [tools_and_pdk_configs](./tools_and_pdk_configs/).

## Development roadmap

- Phase 1: LNA, PA, supporting blocks, and initial reliability planning to support a first MPW. First silicon is targeted in 2027–2028.
- Phase 2: mixer, baseband VGA/TIA, and LO multiplier, with system-level verification against the frequency plan.
- Phase 3: 38.5 GHz PLL/VCO and integrated transceiver-slice assembly, including MIMO tiling interfaces.

Dates remain deliberately broad until the MPW, package, and characterization plan are fixed.

## Delivery model

The intended commercial path is Path B: silicon-characterized IP delivered as schematic + GDS + PVT characterization report + FMEDA template. Final AEC-Q100 qualification is the licensee's responsibility on their integrated part number. This repository records pre-silicon R&D and is not a qualification package.

## Heritage and peer projects

The flow and documentation draw on the [IHP Analog Academy](https://github.com/IHP-GmbH/IHP-AnalogAcademy) and the [IIC-JKU open-source IC design projects](https://github.com/iic-jku), alongside the [IHP Open PDK](https://github.com/IHP-GmbH/IHP-Open-PDK). These are references and peer projects, not endorsements or evidence of qualification.

## Licenses

- Designs, including schematics, layouts, and testbenches: [Apache-2.0](./LICENSE)
- Documentation: [CC BY 4.0](./LICENSE-docs)

## Contact

- Maintainer: Omar Al-Ani — [omar@eastgatex.com](mailto:omar@eastgatex.com)
- GitHub: [@OmarAlani1978](https://github.com/OmarAlani1978)
