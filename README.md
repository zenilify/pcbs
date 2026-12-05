# pcbs

PCB designs for prototyping and makers, drawn in KiCad 10.
Mirrored on BoardRepo: <https://boardrepo.com/zenilify>

## Layout

| Path | What lives there |
|---|---|
| `boards/NNN-name/` | One KiCad project per folder (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`) plus its own `README.md` |
| `lib/symbols`, `lib/footprints`, `lib/3dmodels` | Shared project-local libraries for parts the stock KiCad libraries lack |
| `docs/` | Tooling notes and the learning path |
| `_refs/` | Reference designs pulled for study. Git-ignored, never committed |

## Boards

| # | Board | Status |
|---|---|---|
| 001 | [XIAO ESP32-S3 sensor carrier](boards/001-xiao-s3-sensor-carrier/) | spec written, schematic not started |

## Workflow

1. Draw the schematic and the PCB in KiCad; run ERC and DRC until clean.
2. `git commit` the three project files and the board README.
3. Push to BoardRepo from KiCad with the *BoardRepo: Push or Pull* button, or let BoardRepo import this repository.
4. Fabrication outputs are generated with `kicad-cli` into `out/` (git-ignored) and attached to a release.

See [docs/TOOLING.md](docs/TOOLING.md) for the commands and [docs/LEARNING-PATH.md](docs/LEARNING-PATH.md) for the plan.

## License

Hardware designs in this repository are licensed under the
[CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (`CERN-OHL-P-2.0`).
