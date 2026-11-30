# LightMeter Mini

[![License: CERN-OHL-S v2](https://img.shields.io/badge/License-CERN--OHL--S%20v2-blue.svg)](https://ohwr.org/cern_ohl_s_v2.txt)

A compact reflected light meter for analog film cameras. Mounts on the camera hot shoe, reads scene brightness, and calculates correct exposure settings (aperture / shutter speed for a given ISO).

---

## Hardware Overview

| Parameter       | Choice                                          |
|-----------------|-------------------------------------------------|
| MCU             | ESP32-S3-MINI-1 (native USB)                    |
| Light sensor    | TSL2591 — 188 µLux to 88,000 Lux dynamic range  |
| Display         | 0.96" OLED 128×64, SSD1306, I2C                 |
| UI              | 2 tactile buttons (measure/confirm + mode/change)|
| Battery         | LiPo, 500mAh, USB-C charging                    |
| Charger IC      | MCP73831 — 500mA CC/CV                          |
| LDO regulator   | XC6220 — 3.3V, 35µA quiescent current           |
| Form factor     | Hot shoe mount, compact SMD PCB                 |
| Firmware flash  | USB-C native (no USB-UART bridge needed)        |
| Components      | SMD 0603, SOT-23 — beginner-friendly packages   |

---

## System Block Diagram

```
USB-C (5V)
    │
    ├──► MCP73831 charger ──► LiPo battery (protected cell)
    │                               │
    │                        P-ch MOSFET (reverse polarity + power path)
    │                               │
    └──[1N5819]─────────────────────┤
                                    │
                              XC6220 LDO
                                    │
                               3.3V rail
                          ┌─────────┼──────────┐
                          │         │          │
                     ESP32-S3   TSL2591      SSD1306
                     MINI-1     (I2C 0x29)  (I2C 0x3C)
                          │
                     Button 1 (measure)
                     Button 2 (mode)
                     USB-C D+/D- (native USB)
                     VBAT_DIV (ADC battery monitor)
```

---

## Power Design Highlights

- **Power path management** — P-channel MOSFET isolates battery when USB is connected; circuit runs from VBUS while charging simultaneously
- **Reverse polarity protection** — same MOSFET blocks reverse battery insertion
- **Battery monitoring** — resistor divider (100kΩ / 320kΩ) feeds ESP32 ADC; firmware shows low-battery warning before PCM cutoff
- **Low quiescent LDO** — XC6220 at ~35µA vs AMS1117 at ~5mA; meaningful battery life difference
- **ESD protection** — USBLC6-2SC6 on USB D+/D- lines, placed directly at connector

---

## Repository Structure

```
lightmeter-mini/
├── docs/
│   ├── decisions/          ← Design decisions log (what, why, what was rejected)
│   ├── datasheets/         ← IC datasheets (PDF)
│   └── references/         ← App notes, articles
├── hardware/
│   ├── light-meter-v4/     ← Main KiCad project (schematic + PCB)
│   ├── power-management-v0.1/ ← Power section test board (gerbers included)
│   ├── light-sensor-evaluation/ ← TSL2591 evaluation board
│   └── bom/                ← Bill of materials
├── firmware/               ← ESP32-S3 firmware (coming)
└── notes/                  ← Session-by-session learning notes
```

---

## Development Progress

- [x] Stage 1 — Project spec & block diagram
- [x] Stage 2 — Component selection & BOM
- [x] Stage 3 — Power section schematic (charger + protection + LDO)
- [x] Stage 4 — Power section PCB (fabricated & tested)
- [ ] Stage 5 — Main board schematic (ESP32 + I2C + buttons + USB-C)
- [ ] Stage 6 — Full schematic review & DRC
- [ ] Stage 7 — Main board PCB layout
- [ ] Stage 8 — Gerber export & fabrication order
- [ ] Stage 9 — Assembly & soldering
- [ ] Stage 10 — Bring-up & firmware

---

## Key Design Decisions

A full log is in [`docs/decisions/design-decisions.md`](docs/decisions/design-decisions.md). Highlights:

- **ESP32-S3-MINI-1** chosen over WROOM-32 for native USB — eliminates USB-UART bridge IC
- **TSL2591** chosen over BH1750 for 188 µLux low-end sensitivity — critical for indoor/low-light metering
- **Protected LiPo cell** (built-in PCM) instead of discrete DW01A — saves space without compromising safety
- **Reflective metering** over incident — simpler mechanically, no dome diffuser needed
- **2 buttons** over rotary encoder — hot shoe form factor is too small for an encoder

---

## License

Hardware is open source. Schematics and PCB files are released under [CERN-OHL-S v2](https://ohwr.org/cern_ohl_s_v2.txt) — strongly reciprocal: derivatives must be released under the same license.
