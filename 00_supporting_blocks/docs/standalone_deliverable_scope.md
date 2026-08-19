# Standalone Deliverable Scope — Bandgap + LDO

The 00a Banba bandgap and 00b 100 mA LDO are jointly licensable as a standalone SG13G2 analog foundation, independent of the 77 GHz automotive transceiver slice.

## Why bundle bandgap + LDO

- A bandgap without a regulated rail is often not immediately useful to a licensee — most integrations need both.
- Verification is shared: PVT and Monte Carlo runs cover the full reference-and-regulation loop together.
- Layout and floorplan are co-designed to minimize parasitic coupling from the LDO pass device back into the bandgap reference.
- Selling as a pair increases per-deal value by ~30–50% with only ~15% incremental design effort.

## Target licensees

- **Fabless startups on SG13G2** building anything from radar SoCs to biomedical instrumentation to satcom modems
- **Design-service houses** offering SG13G2 turnkey services who want a proven analog foundation
- **X-FAB XR13 customers** — X-FAB licensed IHP's SiGe BiCMOS technology in 2022 for a Paris-based volume manufacturing platform ([Microwave Journal, 2022](https://www.microwavejournal.com/articles/38837-licensing-agreement-between-x-fab-and-ihp-leibniz-institute-leads-to-sige-bicmos-platform)). Portability from SG13G2 to XR13 is process-similar but requires re-verification; scoped as a separately quoted engagement.
- **Academic and research spinouts** needing production-grade analog IP without building it themselves

## Delivery package

A licensee receives:

1. Schematic files (Xschem)
2. Extracted post-layout netlist
3. GDS layout (full hierarchy)
4. PVT characterization report (design + silicon)
5. Monte Carlo analysis (mismatch + process, ≥ 200 samples)
6. Silicon measurement report (post-first-MPW)
7. Trim procedure and register map (for 00c interface if licensed together)
8. FMEDA template (block-level failure-mode enumeration and diagnostic coverage estimates)
9. Integration guide (floorplan hints, decoupling, thermal considerations)
10. Application note (typical use, common pitfalls)

## Delivery model

Path B (silicon-characterized): SilicoWeave characterizes on its own MPW silicon and delivers measured data. The licensee runs final AEC-Q100 qualification on their integrated part number. This keeps our qualification cost bounded while providing the licensee real silicon confidence.

## Not included

- Full AEC-Q100 qualification report (licensee's responsibility)
- Wafer-level acceptance testing (licensee or foundry service)
- Custom trim ranges or output voltages beyond the ± 5% / 1.2–1.8 V standard offering (scoped as a paid derivative)
