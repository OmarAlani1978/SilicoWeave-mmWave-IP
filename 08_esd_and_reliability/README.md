# Block 08 — ESD and Reliability

> Cross-cutting block, populated throughout Phases 1–3. Designed to AEC-Q100 Grade 1 requirements — not currently qualified.

## Scope

This folder collects the design evidence and plans for ESD strategy, latch-up analysis, electromigration (EM) budget, and PVT/Monte Carlo coverage across the radar slice.

## Work items

- Select and simulate ESD structures using the IHP PDK's ESD device models, with RF-port parasitic impact documented.
- Target 2 kV HBM / 500 V CDM for internal analog interfaces and 4 kV HBM for RF ports using ESD-optimized diode structures.
- Plan latch-up verification aligned to JEDEC JESD78.
- Maintain current-density, temperature, via-array, and interconnect lifetime assumptions for EM review.
- Require TT/FF/SS × VDD ±10% × −40 to +125 °C coverage and ≥200 Monte Carlo samples per corner for critical parameters.

PDK-model simulation and layout review are not replacements for final part qualification. Package, assembly, and the licensee's integrated part number determine the final qualification plan.
