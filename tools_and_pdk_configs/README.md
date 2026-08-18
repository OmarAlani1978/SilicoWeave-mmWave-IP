# Tools and PDK Configurations

Shared configuration location for the SG13G2 design flow.

## Intended contents

- KLayout technology files, DRC decks, LVS/PEX configuration, and run notes.
- Xschem symbols and project templates.
- ngspice model includes, corner-selection helpers, and simulation conventions.
- Docker container setup notes for reproducible RF simulation.

The golden-reference flow is the `hpretl/iic-osic-tools:latest` Docker environment described in [docs/setup.md](../docs/setup.md). Native WSL2 remains useful for scripts, documentation, and Git work. PDK revisions and deck checksums should be recorded with any reported result.
