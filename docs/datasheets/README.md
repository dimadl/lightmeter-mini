# Datasheets

Download these datasheets and save them in this folder as PDF files.
Read them before drawing each schematic section — the application circuits inside are the reference.

## Required Downloads

| IC              | Part Number         | Where to find                                                                 | Filename to save as          |
|-----------------|---------------------|-------------------------------------------------------------------------------|------------------------------|
| MCU module      | ESP32-S3-MINI-1     | https://www.espressif.com/sites/default/files/documentation/esp32-s3-mini-1_mini-1u_datasheet_en.pdf | esp32-s3-mini-1-datasheet.pdf |
| Light sensor    | TSL2591             | https://ams.com/documents/20143/36005/TSL2591_DS000338_6-00.pdf               | tsl2591-datasheet.pdf        |
| Charger IC      | MCP73831            | https://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf                | mcp73831-datasheet.pdf       |
| LDO regulator   | XC6220              | https://www.torexsemi.com/file/xc6220/XC6220.pdf                              | xc6220-datasheet.pdf         |
| Battery protect | DW01A               | Search "DW01A datasheet" on LCSC or AllDatasheet                              | dw01a-datasheet.pdf          |
| Protection FET  | FS8205              | Search "FS8205 datasheet" on LCSC                                             | fs8205-datasheet.pdf         |

## What to Look For in Each Datasheet

### MCP73831 (charger)
- Page: "Typical Application" — this shows exactly how to wire it
- Key: RPROG resistor value table (sets charge current)
- Key: STAT pin behavior (tells you charge status)

### XC6220 (LDO)
- Page: "Application Circuit" — minimal external components
- Key: Required input/output capacitor values

### TSL2591 (light sensor)
- Page: "Typical Application Circuit"
- Key: I2C address (0x29), decoupling cap requirements
- Key: Register map (needed for firmware)

### ESP32-S3-MINI-1 (MCU)
- Page: "Peripheral Schematics" — shows recommended power decoupling
- Key: GPIO pin assignments
- Key: USB D+ / D- pins for native USB
- Key: Boot mode pins (BOOT, EN)

### DW01A + FS8205 (battery protection)
- These work as a pair — look for the combined application circuit
- Key: Wiring between DW01A control pins and FS8205 gate pins
