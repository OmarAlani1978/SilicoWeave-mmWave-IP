# Block 06 — 38 GHz PLL/VCO Architecture Decision

## Context

The 77 GHz automotive short-range radar slice uses a 38.0–40.5 GHz fractional-N PLL/VCO followed by local ×2 generation of the 76.0–81.0 GHz LO. This is a Phase 3 integration block and a design target, not a qualified automotive synthesizer.

## Decision

Route and distribute 38.5 GHz where practical, then double locally near the mixer and PA using Block 04. The PLL/VCO accepts an external 40–100 MHz XO reference and supports FMCW-compatible fractional-N chirping.

```text
XO 40–100 MHz → fractional-N PLL/VCO at 38.0–40.5 GHz → local ×2 → 76.0–81.0 GHz LO
                                                               ├─> mixer
                                                               └─> PA
```

## Rationale

- Routing 38.5 GHz is materially easier than routing 77 GHz through a tileable transceiver layout.
- Local doubling confines the most loss-sensitive 77 GHz routing to short, controlled paths.
- The partition supports local LO buffering, phase trim, and coupling control at each MIMO tile.
- The subharmonic strategy is consistent with the general architecture used in production automotive-radar ICs from suppliers such as [NXP](https://www.nxp.com/products/radio-frequency/radar-transceivers:RADAR-TRANSCEIVERS) and [Infineon](https://www.infineon.com/cms/en/product/sensor/radar-sensors/radar-sensor-ics/). Their product implementations are proprietary; this is a system partitioning rationale, not a claim of design equivalence.

## Verification priorities

1. Fractional-N chirp linearity, settling, and reference-spur assessment.
2. VCO phase noise, tuning coverage, and start-up across PVT.
3. Doubler conversion and fundamental/harmonic rejection under representative loading.
4. Distribution loss, LO leakage, supply coupling, and tile-to-tile phase budget.
5. Extracted-passive and package-aware top-level analysis.

## Non-goals

This decision does not define a complete radar timing engine, digital calibration algorithm, package, or safety case. Final AEC-Q100 qualification remains the licensee's responsibility on the integrated part number.
