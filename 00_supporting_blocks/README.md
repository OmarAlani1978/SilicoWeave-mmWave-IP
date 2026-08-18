# Supporting Blocks

> First-class deliverables for the 77 GHz automotive radar transceiver slice, not afterthoughts.

## Role

This folder contains the common infrastructure that makes the RF/analog blocks repeatable: a Banba-topology bandgap reference, bias-current generators, and SPI/OTP functions for gain and trim control. It is shared by Blocks 01–07 and verified with Block 08 reliability work.

## Bandgap targets

| Parameter | Design target |
|---|---:|
| Output reference | 1.20 V ±0.5% |
| Temperature coefficient | <30 ppm/°C over −40 to +125 °C |
| PSRR | >60 dB at DC |
| Supply current | <15 µA |

The starting design reference is the [IHP Analog Academy Banba bandgap module](https://github.com/IHP-GmbH/IHP-AnalogAcademy/tree/main/modules/module_1_bandgap_reference). It informs methodology only; the slice implementation needs its own SG13G2, PVT, trim, and reliability verification.

## Planned cells

| Cell | Purpose |
|---|---|
| Bandgap reference | Stable reference for bias and trim circuits. |
| Bias-current generators | Distributed PTAT/CTAT and RF bias generation. |
| SPI/OTP control | Gain, trim, and production-calibration control. |
| Decoupling and supply filtering | Local 1.5 V rail isolation. |
| Interface protection hooks | Coordination with the Block 08 ESD strategy. |

Designed to AEC-Q100 Grade 1 requirements — not currently qualified.
