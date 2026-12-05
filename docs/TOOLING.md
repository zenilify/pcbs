# Tooling

Verified on cachy, 2026-12-05.

| Tool | Version | Used for |
|---|---|---|
| KiCad | 10.0.8 | Schematic, PCB, 3D view |
| `kicad-library`, `kicad-library-3d` | 10.0.8 | Stock symbols (224 libraries), footprints (155), 3D models |
| `kicad-cli` | 10.0.8 | ERC, DRC, plots, Gerbers, BOM, renders, from the shell |
| BoardRepo for KiCad plugin | 0.8.0 | Push and pull a project from inside KiCad |

## kicad-cli quick reference

Run from a board folder; `NAME` is the project name.

```sh
# Electrical rules check on the schematic
kicad-cli sch erc NAME.kicad_sch --severity-all --exit-code-violations -o out/erc.rpt

# Design rules check on the PCB (also checks schematic parity)
kicad-cli pcb drc NAME.kicad_pcb --schematic-parity --severity-all --exit-code-violations -o out/drc.rpt

# Schematic as PDF, BOM as CSV
kicad-cli sch export pdf NAME.kicad_sch -o out/NAME-schematic.pdf
kicad-cli sch export bom NAME.kicad_sch -o out/NAME-bom.csv

# Fabrication files
kicad-cli pcb export gerbers NAME.kicad_pcb -o out/gerbers/
kicad-cli pcb export drill   NAME.kicad_pcb -o out/gerbers/

# 3D render of the board
kicad-cli pcb render NAME.kicad_pcb -o out/NAME-top.png --side top
```

## Project-local libraries

Parts missing from the stock libraries go in `lib/`. In each project add them
through *Preferences → Manage Symbol Libraries → Project Specific Libraries*
with the path `${KIPRJMOD}/../../lib/symbols/<file>.kicad_sym`, so the project
opens on any machine.
