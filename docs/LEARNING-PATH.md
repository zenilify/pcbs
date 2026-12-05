# Learning path

Each step ends with something you can check. Boards are numbered in the order
they get harder.

## Board 001 — XIAO ESP32-S3 sensor carrier (through-hole)

| Step | Do | Done when |
|---|---|---|
| 1 | Fill in the *Measure before drawing* table in `boards/001-xiao-s3-sensor-carrier/README.md` | every row has an answer |
| 2 | KiCad → *File → New Project*, folder `boards/001-xiao-s3-sensor-carrier`, name `xiao-s3-sensor-carrier` | the three project files exist |
| 3 | Schematic: place `Connector:Conn_01x07_Socket` ×2, `Conn_01x04_Socket` ×3, `Device:R` ×2, `Device:C`, power symbols; name nets with labels (`SDA`, `SCL`, `3V3`, `GND`) | `kicad-cli sch erc` reports 0 violations |
| 4 | Assign footprints (`Connector_PinSocket_2.54mm`, `Resistor_THT`, `Capacitor_THT`) | every symbol has a footprint |
| 5 | PCB: *Update PCB from Schematic*, draw the outline on `Edge.Cuts`, place parts using the measured row spacing, route, add the bottom ground pour | `kicad-cli pcb drc --schematic-parity` reports 0 |
| 6 | Print the board 1:1 on paper and lay the real modules on it | every pin lines up |
| 7 | Commit, then push to BoardRepo with the plugin button | the board shows at boardrepo.com/zenilify |
| 8 | Ask Claude for a BoardRepo review and checks | findings are fixed or accepted |
| 9 | Export Gerbers, order, solder, run an I²C scan | both sensors and the OLED answer |

## Next boards, from parts already on the bench

| # | Idea | New skill it teaches |
|---|---|---|
| 002 | Voice-satellite carrier: XIAO ESP32-S3 + INMP441 I²S microphone + MAX98357 I²S amplifier + speaker connector | I²S routing, separating audio and digital ground return paths, decoupling |
| 003 | Plant-sensor node for the Freenove ESP32-WROOM: screw terminals, capacitive soil probe input, battery divider | analog inputs, power budgeting, connectors for field wiring |
| 004 | Grove I²C hub for the M5Stack units (PaHub, NFC, MIC) | custom footprints for Grove/HY2.0 connectors, a project-local library in `lib/` |
| 005 | First surface-mount board: an ESP32-S3-WROOM-1 module on your own PCB with USB-C, regulator and boot/reset buttons | SMD footprints, USB differential pair, antenna keep-out, hot-air assembly with the 858D |

## Where to look things up

- BoardRepo public library: search by part, then open the schematic of a real board that uses it.
- KiCad's own *Getting Started* guide: *Help → Getting Started in KiCad*.
