# Bill of Materials — LightMeterV4

Status: DRAFT — availability not yet verified

| # | Component         | Part Number            | Package    | Qty | Purpose                  | Source (TBD)  |
|---|-------------------|------------------------|------------|-----|--------------------------|---------------|
| 1 | MCU module        | ESP32-S3-MINI-1        | SMD module | 1   | Main processor           | Mouser/LCSC   |
| 2 | Light sensor      | TSL2591                | FN-6       | 1   | Light measurement        | Mouser/LCSC   |
| 3 | OLED display      | 0.96" SSD1306 128x64   | Module     | 1   | Display                  | AliExpress    |
| 4 | Charger IC        | MCP73831T-2ACI/OT      | SOT-23-5   | 1   | LiPo charging            | Mouser/LCSC   |
| 5 | LDO regulator     | XC6220B331MR-G         | SOT-23-5   | 1   | 3.3V power rail          | Mouser/LCSC   |
| 6 | LiPo protection   | DW01A                  | SOT-23-6   | 1   | Battery protection IC    | LCSC          |
| 7 | Protection MOSFET | FS8205 (dual MOSFET)   | SOT-23-6   | 1   | Battery protection FET   | LCSC          |
| 8 | USB connector     | USB-C receptacle SMD   | SMD        | 1   | Power + firmware flash   | LCSC          |
| 9 | Tactile button    | 3x4mm or 4x4mm SMD     | SMD        | 2   | User input               | LCSC          |
|10 | LiPo battery      | 3.7V 500mAh            | —          | 1   | Power source             | Local         |

## Passives (TBD — values calculated during schematic)

| # | Component    | Value    | Package | Qty | Purpose                          |
|---|--------------|----------|---------|-----|----------------------------------|
| 1 | Resistor     | RPROG    | 0603    | 1   | MCP73831 charge current set      |
| 2 | Resistor     | 4.7kΩ    | 0603    | 2   | I2C pull-ups (SDA + SCL)         |
| 3 | Capacitor    | 100nF    | 0603    | ~4  | Bypass / decoupling              |
| 4 | Capacitor    | 10µF     | 0805    | 2   | Bulk decoupling (LDO in/out)     |

## Notes
- All resistors and capacitors: 0603 package (beginner-friendly SMD size)
- Verify all parts are available before starting schematic
- Download datasheets for ICs #1–#8 and save in docs/datasheets/
