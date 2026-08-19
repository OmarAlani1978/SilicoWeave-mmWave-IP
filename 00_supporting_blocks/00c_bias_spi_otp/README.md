# 00c · Bias Generators, SPI, and OTP Trim

Slice-internal support block. Distributes PTAT/CTAT bias currents to Blocks 01–07 and provides a 3-wire SPI + OTP layer for trim, gain control, and production calibration.

Not marketed as a standalone deliverable — its value is coupled to the transceiver slice architecture. Documented here for completeness and to support the slice integration in `07_transceiver_slice_top/`.

Designed to AEC-Q100 Grade 1 requirements (−40 to +125 °C) — not currently qualified.

## Functions

- **Bias current distribution:** PTAT and CTAT reference currents mirrored out to each RF/analog block, sized per block requirement
- **SPI slave interface:** 3-wire (SCLK, SDIO, CSB), 16-bit register space
- **OTP overlay:** fuse-programmed defaults for factory calibration; SPI can override at runtime
- **Register map:** LNA/PA bias trim, VGA gain code, PLL divider settings, ESD test-mode enable

## Design targets

| Parameter | Target |
|---|---:|
| SPI clock rate | up to 20 MHz |
| Register bank size | 32 × 16-bit |
| OTP cells | 128 bits (one-time programmable) |
| Bias current output count | ≥ 12 mirrored outputs |
| Bias current accuracy | ± 5% across PVT after trim |
| Supply | 1.5 V logic + 1.5 V analog bias |
| Standby current | < 5 µA when CSB inactive |

## Development phase

Follows F1 (bandgap + LDO) silicon. Not a standalone product. Design starts once F2 (24 GHz LNA) taping-out because bias infrastructure needs to be in place for the LNA to operate.

## Notes

The OTP block is the least mature area of this deliverable. If IHP does not have a suitable OTP macro in the SG13G2 PDK, a smaller e-fuse array or laser-trim resistor bank is the fallback. To be decided during architecture phase.
