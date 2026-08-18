# AEC-Q100 Grade 1 Design Notes

> This is a design-target document, not a qualification report. “Designed for AEC-Q100 Grade 1” means the stated design conditions are used in implementation and verification planning; it does not establish qualification under AEC-Q100.

## Common environmental target

All RF and analog blocks target operation from −40 to +125 °C. The supporting bias, trim, and control functions must be verified over the same range where they affect RF/analog performance.

## Block-by-block meaning

| Block group | Grade 1 design meaning |
|---|---|
| LNA, mixer, PA, LO multiplier, PLL/VCO | Temperature-aware bias, gain/noise/linearity or phase-noise simulations; breakdown and supply-margin review; extracted-layout sign-off plan. |
| VGA/TIA and supporting blocks | Gain/noise/offset/trim verification over temperature, supply, and process; start-up and control-state review. |
| Transceiver slice | LO isolation, TX-to-RX leakage, supply coupling, thermal gradients, and integration test plan. |
| ESD and reliability | PDK-model-based ESD selection, latch-up assessment, electromigration budget, and documented PVT/Monte Carlo coverage. |

## ESD and latch-up targets

- Internal analog interfaces: 2 kV HBM and 500 V CDM design targets.
- RF ports: 4 kV HBM design target using RF-aware, ESD-optimized diode structures.
- Latch-up: design and test planning aligned to JEDEC JESD78.
- IHP PDK ESD device models are the starting point for simulation; package, pad-ring, and final test configuration must be reviewed with the integrated product.

## PVT and statistical verification

Critical specifications require TT, FF, and SS process corners across VDD ±10% and temperature corners spanning −40 to +125 °C. Critical parameters use at least 200 Monte Carlo samples per corner. The exact parameter list, pass/fail criteria, model revision, and statistical confidence statements must be recorded with each characterization report.

## Evidence boundary

Pre-silicon simulation, PDK models, layout checks, and silicon characterization are separate forms of evidence. Qualification requires the licensee's final integrated part, assembly, test flow, and qualification plan.

## Reference standards and models

- [AEC-Q100 base document](https://www.aecouncil.com/Documents/AEC_Q100_Rev_H_Base_Document.pdf)
- [JEDEC JESD78 latch-up standard](https://www.jedec.org/standards-documents/docs/jesd78e)
- [IHP Open PDK / SG13G2 models](https://github.com/IHP-GmbH/IHP-Open-PDK)
