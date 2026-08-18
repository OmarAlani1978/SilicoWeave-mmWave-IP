# Contributing to SilicoWeave mmWave IP

> SilicoWeave is currently a single-maintainer project. External contributions are welcomed but limited in scope until the Phase 1 77 GHz LNA and PA reach silicon characterization.

## What we accept right now

- Bug reports — broken testbenches, simulation errors, doc typos.
- Documentation improvements — clearer design notes, references, integration guides.
- Methodology suggestions — better testbench templates, EM-aware layout tips for SG13G2.
- Cross-checks — independent simulation of committed schematics on a different setup.

## What we do not accept right now

- New top-level blocks — the 77 GHz automotive transceiver-slice scope is intentionally controlled.
- Pull requests against silicon-characterized cells without prior discussion.
- IP contributions without clear provenance and a signed contributor agreement (see below).

## Contributor IP / provenance

Because this repo is the foundation of a commercial IP portfolio, all contributions to circuit designs (schematics, layouts, testbenches that meaningfully affect a design) require:

1. A statement that the contributor is the sole author and has the right to license the work.
2. Agreement that the contribution is licensed under the repo's Apache-2.0 design license.
3. For non-trivial design contributions: a brief signed Contributor License Agreement, provided on request.

Documentation contributions under CC BY 4.0 require attribution.

## Workflow

1. Open an issue describing the proposed change before opening a PR.
2. Branch off `main` with a descriptive name, for example `lna/77ghz-match-tweak`.
3. Keep PRs focused — one logical change per PR.
4. Include simulation results and DRC/LVS clean reports for any design change.
5. State the PDK revision, PVT coverage, and temperature assumptions for RF/analog result changes.

## Code of conduct

Be technically honest and personally respectful. That's it.
