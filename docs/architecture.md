# 77 GHz Automotive Short-Range Radar Transceiver Slice Architecture

> System design target: 76–81 GHz automotive short-range radar. Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Scope

This document defines the first 1TX/1RX transceiver slice. It is a tileable RF/analog front end for a larger radar module; the ADC, digital chirp control, calibration processor, package, antenna array, and final vehicle-level safety concept are outside this repository.

## Signal chains

### RX chain

`Antenna → LNA → Mixer → VGA/TIA → external ADC`

The LNA establishes receiver noise performance, the active mixer provides down-conversion, and the VGA/TIA drives the external ADC interface. I/Q implementation and anti-alias filtering are integration choices for the slice and package.

### TX chain

`LO multiplier → PA → antenna`

The PA is a compact 76–81 GHz transmit block. Antenna gain and package loss are system parameters; neither is included in the PA output-power target.

### LO chain and frequency plan

`External XO (40–100 MHz) → 38.0–40.5 GHz fractional-N PLL/VCO → ×2 LO multiplier → 76.0–81.0 GHz LO → mixer + PA`

```text
External XO                 38.0–40.5 GHz                     76.0–81.0 GHz
40–100 MHz ──> PLL/VCO ─────────────────> ×2 doubler ────────> LO distribution
                                              │                     ├─> RX mixer
                                              └─────────────────────└─> TX PA drive

RX: antenna ─> 76–81 GHz LNA ─> mixer ─> 100 kHz–15 MHz VGA/TIA ─> external ADC
TX: LO doubler ───────────────────────────────────────────────────> 76–81 GHz PA ─> antenna
```

Routing 38.5 GHz globally and doubling locally reduces distribution loss, unwanted radiation, and phase-trimming difficulty relative to a 77 GHz global LO route.

## Target cascade and link-budget allocation

| Stage | Gain / conversion gain | Noise target | Allocation note |
|---|---:|---:|---|
| LNA | ≥16 dB | ≤5.0 dB typical | First-stage NF and match dominate receiver sensitivity. |
| Mixer | ≥6 dB | ≤12 dB DSB | Active double-balanced baseline. |
| VGA/TIA | 10–50 dB | ≤8 nV/√Hz input-referred at maximum gain | Sets ADC drive and dynamic-range trade-off. |
| RX total | 32–72 dB | <8 dB budget | Budget to be verified with extracted models and representative IF filtering. |

For a 15 MHz noise bandwidth, thermal noise is about −102.2 dBm before receiver NF. An 8 dB budget gives roughly −94.2 dBm at the receiver input before implementation margin. The −95 dBm return target is therefore a system-level detection objective that relies on stated bandwidth and FMCW processing gain; it is not a standalone sensitivity guarantee.

## Dynamic range

The programmable 10–50 dB VGA range gives the slice a nominal 40 dB analog gain-control span. Usable receiver dynamic range will depend on mixer compression, VGA/TIA linearity, IF filtering, ADC full scale, antenna leakage, and package coupling. Those values are to be budgeted at slice integration rather than inferred from individual block targets.

## Supply and environmental plan

- Unified 1.5 V RF/analog rail for LNA, mixer, PA, PLL/VCO, LO multiplier, and VGA/TIA.
- Local filtering, decoupling, start-up sequencing, and bias distribution are part of the top-level design.
- Temperature design target: −40 to +125 °C.
- Required PVT coverage: TT/FF/SS, VDD ±10%, and temperature corners, with Monte Carlo evidence for critical parameters.

The 1.5 V common rail is a design decision. It does not remove the need for local supply rejection, isolation, or HBT breakdown checks.

## Integration boundaries

The top-level slice will define 50 Ω RF interfaces or package-aware equivalents, differential LO interfaces, calibrated bias/trim controls, and an external ADC interface. The final antenna, package, ECU, and integrated part number remain licensee-specific.
