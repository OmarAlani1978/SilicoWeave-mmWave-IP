# Block 07 — Integrated 1TX/1RX Transceiver Slice

> Status: Phase 3 block. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Scope

This block integrates the 77 GHz LNA, down-mixer, IF VGA/TIA interface, 38.5 GHz PLL/VCO, local LO multiplier, and PA into a 1TX/1RX slice intended for MIMO tiling.

## Integration priorities

- Define repeatable RF, LO, bias, SPI/OTP, and external-ADC interfaces for array tiling.
- Keep global LO distribution at 38.5 GHz where possible and double locally at the mixer/PA region.
- Budget TX-to-RX leakage, LO feedthrough, supply coupling, substrate coupling, and radiated coupling before tape-out.
- Place high-power PA output routing and sensitive LNA input routing with physical separation, shielding, controlled ground return, and package-aware antenna interfaces.
- Track EMI/coupling allocation as a quantitative budget, not a post-layout observation.

The tile does not by itself define antenna-array geometry, package, ECU, ADC, radar DSP, or final vehicle-level functional-safety implementation.
