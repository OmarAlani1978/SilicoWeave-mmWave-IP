# 77 GHz Short-Range Radar Link-Budget Notes

> Planning values only. They are not measured performance, a radar-range claim, or a sensitivity guarantee.

## Receiver cascade

| Stage | Target | Notes |
|---|---:|---|
| LNA | Gain = 16 dB; NF = 5 dB | 76–81 GHz input stage. |
| Mixer | Conversion gain = 6 dB; NF_DSB = 12 dB | Active double-balanced baseline. |
| VGA/TIA | Gain = 10–50 dB; input-referred noise density ≤8 nV/√Hz at maximum gain | IF path and external-ADC driver. |

The overall receiver NF budget is <8 dB. Using a 15 MHz noise bandwidth, the thermal-noise reference is approximately −102.2 dBm. With an 8 dB NF allowance, the unprocessed input-noise reference is approximately −94.2 dBm. Detecting −95 dBm returns therefore requires the bandwidth, detection threshold, chirp, coherent integration, calibration, and implementation margin to be stated for the system; FMCW range/Doppler processing can provide processing gain.

The RF/IF gain budget is 32–72 dB before any additional IF filtering or ADC-interface gain. Large-signal limits, TX leakage, antenna mismatch, package loss, and ADC full scale determine the usable dynamic range.

## Transmit allocation

`38.5 GHz PLL → LO doubler → PA → antenna`

The PA target is Psat ≥+15 dBm typical, with a +17 dBm stretch goal. For a nominal 12 dBi automotive patch antenna and before feed/package loss:

\[
\mathrm{EIRP} pprox P_{\mathrm{PA}} + G_{\mathrm{antenna}}
\]

This gives approximately +27 dBm EIRP at +15 dBm PA output and +29 dBm at the +17 dBm stretch target. Conducted loss, radome loss, mismatch, duty cycle, regulatory limits, and array implementation are not included.

## Verification work items

- Apply Friis cascade analysis using extracted S-parameters and noise data.
- Recalculate over PVT, package, antenna, and IF-filter assumptions.
- Use measured silicon and a specified detection algorithm before publishing any sensitivity or range figure.
