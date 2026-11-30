# Session 1 — Project Definition & Block Diagram

Date: 2026-10-28

---

## What We Decided

### Project Goal
Build a compact **reflected-light meter** for analog film cameras.
- Mounts on the camera **hot shoe**
- Reads scene brightness and calculates correct exposure settings (aperture / shutter speed for given ISO)
- Fully self-contained with battery and display

---

## System Block Diagram

```
                    ┌─────────────────────────────────────┐
                    │            LiPo Battery              │
                    └──────────────┬──────────────────────┘
                                   │
                    ┌──────────────▼──────────────────────┐
                    │         USB-C Connector              │
                    │   (charging + UART firmware flash)   │
                    └──────────────┬──────────────────────┘
                                   │
                    ┌──────────────▼──────────────────────┐
                    │       Battery Charger IC             │
                    │          MCP73831                    │
                    └──────────────┬──────────────────────┘
                                   │
                    ┌──────────────▼──────────────────────┐
                    │       3.3V LDO Regulator             │
                    │           XC6220                     │
                    └──┬───────────┬───────────┬──────────┘
                       │           │           │
         ┌─────────────▼─┐  ┌──────▼──────┐  ┌▼────────────────┐
         │  ESP32-S3-     │  │  TSL2591    │  │   OLED Display  │
         │  MINI-1        │  │ (I2C 0x29) │  │   (I2C 0x3C)    │
         │                │  └─────────────┘  └─────────────────┘
         │  GPIO ──────── I2C SDA/SCL (shared bus)
         │  GPIO ──▶ Button 1 (measure / confirm)
         │  GPIO ──▶ Button 2 (mode / value change)
         └────────────────┘
```

---

## Key Concepts Learned

### Why power section comes first
Every subsystem needs stable power. If the power supply is noisy or wrong voltage,
everything else misbehaves. Design power first, verify it, then build on top.

### Why use a module (ESP32-S3-MINI-1) instead of bare chip
- Bare ESP32 chip requires RF layout expertise (antenna, impedance matching) — advanced
- A module has all that done already, certified, shielded
- Just drop it on the board and route power + GPIO

### Why ESP32-S3-MINI-1 specifically
- Has **native USB** built into the chip
- This means USB-C can flash firmware directly — no extra USB-to-UART bridge IC needed
- Saves PCB space and reduces component count

### Why TSL2591 for light sensing
- Very wide dynamic range (188 µLux to 88,000 Lux) — perfect for photography
- I2C interface — easy to wire, shares bus with OLED
- Good library support in Arduino/ESP-IDF ecosystem
- Address: 0x29

### Why OLED SSD1306
- Common, cheap, tiny (0.96" 128x64)
- I2C interface — easy to wire
- Great contrast, readable in most lighting
- Address: 0x3C

### Why MCP73831 for charging
- Cleaner and smaller than TP4056
- SOT-23-5 package — beginner-solderable
- Simple application circuit (few external components)
- Charges at up to 500mA (configurable with one resistor)

### Why XC6220 for LDO regulation
- Very low quiescent current → better battery life when idle
- SOT-23-5 package — beginner-solderable
- 3.3V fixed output, suitable for ESP32 and all peripherals

### LiPo protection — MANDATORY
LiPo batteries are dangerous if:
- Over-discharged (below ~2.5V) — permanent damage
- Over-charged (above ~4.2V) — fire risk
- Short circuited

Always add a **protection IC** (e.g. DW01A + FS8205 MOSFET pair) between the battery
and the rest of the circuit. The charger IC alone is not enough.

---

## I2C Bus — Shared Between TSL2591 and OLED

Both devices share 2 wires: SDA and SCL.
Each device has a unique address — they don't interfere.

```
ESP32 GPIO ──── SDA ──┬──── TSL2591 (0x29)
                      └──── OLED    (0x3C)

ESP32 GPIO ──── SCL ──┬──── TSL2591
                      └──── OLED
```

Pull-up resistors (4.7kΩ) needed on SDA and SCL lines — typically one pair per bus.

---

## Components Shortlist (to verify availability)

| Component         | Part Number           | Package    | Purpose              |
|-------------------|-----------------------|------------|----------------------|
| MCU module        | ESP32-S3-MINI-1       | SMD module | Main processor       |
| Light sensor      | TSL2591               | FN 6-pin   | Light measurement    |
| Display driver    | SSD1306 OLED 0.96"    | Module     | Display              |
| Charger IC        | MCP73831T-2ACI/OT     | SOT-23-5   | LiPo charging        |
| LDO regulator     | XC6220B331MR-G        | SOT-23-5   | 3.3V power rail      |
| LiPo protection   | DW01A + FS8205        | SOT-23     | Battery protection   |
| USB connector     | USB-C receptacle      | SMD        | Power + flashing     |

---

## Power Section — Detailed Schematic (Session 1)

```
USB-C VBUS (5V)
      │
      ├──[100nF]──GND        ← decoupling on VDD
      │
      ▼
 ┌─────────────┐
 │  MCP73831   │
 │             │
 │ VDD    VBAT ├────────────────────────────── BAT+ (to battery+)
 │             │
 │        STAT ├──[R2, 1kΩ]──VDD             ← pull-up to VDD (NOT VBAT)
 │             │       │
 │             │      [LED]──GND              ← lights when charging, off when done
 │  PROG       │
 │    │        │
 │  [R1, 2kΩ]  │                             ← sets charge current: 1000/2000 = 500mA
 │    │        │
 │   GND      GND
 └─────────────┘
      │
     VBAT
      │
      ├──[4.7µF]──GND        ← decoupling on battery output
      │
      ▼
 ┌──────────────┐
 │  DW01A       │            ← battery protection IC
 │  + FS8205    │            ← companion MOSFET pair
 └──────┬───────┘
        │
       SYS (protected battery voltage ~3.7V)
        │
        ├──[10µF]──GND       ← bulk cap, XC6220 input
        ├──[100nF]──GND      ← decoupling
        │
        ▼
 ┌─────────────┐
 │   XC6220    │
 │             │
 │  IN     OUT ├──────────────────────── 3V3 rail
 │             │      │
 │   GND       │    [10µF]──GND         ← output cap
 └─────────────┘      │
                    [100nF]──GND        ← output decoupling
```

### ⚠️ Correction note
STAT LED pull-up must go to **VDD** (USB 5V), NOT VBAT.
Reason: VDD is only present when USB is connected (i.e. when charging is possible).
Pulling up to VBAT would power the LED circuit from the battery even when USB is
disconnected, causing unnecessary drain.

### RPROG formula
`IREG (mA) = 1000V / RPROG (Ω)`
- 2kΩ → 500mA
- 10kΩ → 100mA

---

## Next Steps

- [ ] Verify component availability (LCSC / Mouser / DigiKey)
- [ ] Download datasheets for all ICs → save in `docs/datasheets/`
- [ ] Start KiCad project
- [ ] Draw power section schematic (charger + protection + LDO)
