# 00 · Supporting Blocks — Bandgap, LDO, Bias & SPI

This block serves two purposes:

1. **Internal infrastructure** for the 77 GHz automotive radar transceiver slice — every RF and analog block in Blocks 01–07 depends on stable references, bias currents, and digital trim provided here.
2. **Standalone deliverable** — the bandgap + LDO pair is designed and characterized to be licensable independently of the transceiver slice. It has broader addressable markets than the RF blocks and serves as the first commercially shipped IP from this repository.

Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Sub-blocks

| Folder | Cell | Standalone product? | Role in slice |
|---|---|---|---|
| `00a_bandgap_banba/` | Banba-topology bandgap reference | Yes (paired with 00b) | Reference for all RF/analog bias |
| `00b_ldo_100mA/` | 100 mA LDO regulator | Yes (paired with 00a) | 1.5 V regulated rail distribution |
| `00c_bias_spi_otp/` | Bias current generators + SPI/OTP trim | No — slice-internal only | Gain trim, calibration, production programming |

## Why this is a first-class deliverable

The Banba bandgap and companion LDO have addressable markets far beyond automotive radar:

- Any SG13G2 design (radar, backhaul modems, satcom transceivers, sensor front-ends)
- Any X-FAB XR13 design — X-FAB licensed IHP SiGe BiCMOS in 2022 ([Microwave Journal, 2022](https://www.microwavejournal.com/articles/38837-licensing-agreement-between-x-fab-and-ihp-leibniz-institute-leads-to-sige-bicmos-platform)), significantly expanding the SG13G2-compatible IP market
- Mixed-signal ASIC teams needing a portable analog foundation

Characterization requires only DC parametric and standard bench equipment. No mmWave test setup needed. This makes it the fastest path from schematic to silicon-proven IP in the SilicoWeave portfolio.

## Design reference

Starting point: [IHP Analog Academy — module_1_bandgap_reference](https://github.com/IHP-GmbH/IHP-AnalogAcademy/tree/main/modules/module_1_bandgap_reference). Provides methodology only; SG13G2 implementation, PVT closure, trim strategy, and reliability verification are original work.

## Supply and interface conventions

- Input supply: 1.8–2.5 V (LDO input); 1.5 V regulated output feeds all downstream analog and RF blocks
- Reference voltage: 1.20 V ± 0.5% post-trim
- Trim interface: 3-wire SPI (SCLK, SDIO, CSB) with optional OTP overlay
- Temperature: −40 to +125 °C (AEC-Q100 Grade 1 design target)
- ESD: coordinated with `08_esd_and_reliability/`
