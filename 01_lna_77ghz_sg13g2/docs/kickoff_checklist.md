# Block 01 — 77 GHz LNA Phase 1 Kickoff Checklist

## Purpose

This checklist gates the 77 GHz LNA from architecture work into committed schematic capture for the first MPW.

## Checks

- [ ] Confirm IHP SG13G2 PDK revision, npn13G2 model availability, and Docker golden-reference flow.
- [ ] Freeze 76–81 GHz, ≥16 dB gain, ≤5.0 dB typical NF, ≥−16 dBm input P1dB, <15 mW, and 1.5 V working targets.
- [ ] Define −40 to +125 °C, TT/FF/SS, and VDD ±10% simulation matrix.
- [ ] Define 50 Ω or package-aware source/load conditions, pad model, and ground-return assumptions.
- [ ] Build the dual-stage cascode with inductive emitter degeneration and one documented alternate candidate.
- [ ] Sweep npn13G2 area, finger count, ballast, current density, and cascode bias with consistent passive models.
- [ ] Run S-parameter, NF, stability, compression, and sensitivity simulations across the target band.
- [ ] Identify EM-critical inductors, transmission lines, ground paths, and pad transitions.
- [ ] Define at least 200 Monte Carlo samples per critical corner for selected parameters.
- [ ] Record the baseline decision, margins, open risks, and exit criteria before layout work.

## Exit condition

Phase 1 schematic capture begins only when a baseline is documented against the complete PVT/temperature plan. This is design evidence, not AEC-Q100 qualification evidence.
