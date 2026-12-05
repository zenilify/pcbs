# 001 · XIAO ESP32-S3 sensor carrier

A small two-layer, through-hole carrier that replaces a perfboard: a socketed
Seeed XIAO ESP32-S3 with plug-in headers for I²C modules already on the bench.
First board, chosen because every joint can be hand-soldered and every part is
already in `electronics-learning/INVENTORY.md`.

Status: **spec only**. The KiCad project is created in step 2 of
[the learning path](../../docs/LEARNING-PATH.md).

## Requirements

| # | Requirement |
|---|---|
| R1 | XIAO ESP32-S3 sits in two 1×7 female sockets (2.54 mm), removable |
| R2 | One 4-pin socket for the AHT20 + BMP280 combo module (I²C) |
| R3 | One 4-pin socket for the 0.96" SSD1306-type OLED (I²C) |
| R4 | One spare 4-pin I²C header (3V3, GND, SDA, SCL) for a third module |
| R5 | Pull-up resistors on SDA and SCL, each fitted through a solder jumper so they can be left out when a module already has them |
| R6 | All unused XIAO pins broken out to a labelled header |
| R7 | Two-layer board, through-hole parts only, ground pour on the bottom layer, four M3 mounting holes |
| R8 | Silkscreen names every pin of every socket |

## Parts, all from the bench

| Ref | Part | Source in the inventory |
|---|---|---|
| J1, J2 | 1×7 female socket, 2.54 mm | Headers hembra 40-pin, cut to length |
| J3, J4, J5 | 1×4 female socket, 2.54 mm | same |
| J6 | pin header for the spare XIAO pins | from the starter kit |
| R1, R2 | 4.7 kΩ, ¼ W | Kit de resistencias |
| C1 | 100 nF ceramic near the module sockets | Kit 500 capacitores |
| U1 (socketed) | Seeed XIAO ESP32-S3 | XIAO ESP32-S3 ×3 |
| modules | AHT20 + BMP280 combo, OLED 0.96" | SENSORES, PROTO |

## Measure before drawing

A pin order copied from a web page has cost this lab boards before. Read each
of these off the physical part and write the answer in this table; nothing
gets wired in the schematic until its row is filled in.

| Question | How to measure | Answer |
|---|---|---|
| Pin order of the AHT20 + BMP280 module header | read the silkscreen on the module | |
| Pin order of the OLED header | read the silkscreen (the inventory says GND / VCC / SCL / SDA) | |
| Do the modules already carry I²C pull-ups? | multimeter, SDA to VCC with the module unpowered | |
| Distance between the two XIAO pin rows | calipers, centre to centre | |
| Which XIAO pads are SDA and SCL | Seeed XIAO ESP32-S3 pinout sheet, then confirm with an I²C scan on a breadboard | |
| Module outline and mounting-hole positions | calipers | |

## Reference designs

Study these, do not copy files from them (neither states a license):

- <https://boardrepo.com/brunishp/xiao-esp32c6-joyit-bme680-board> — the same idea for a XIAO ESP32-C6: two 1×7 sockets, a sensor socket, a battery divider. Drawn in KiCad 10, 36.5 × 25 mm.
- <https://boardrepo.com/maniek19-eng/sensor-pcb> — a BME280 breakout with a design write-up.
