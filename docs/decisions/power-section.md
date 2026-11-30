# Power Section Design Notes

This file captures the complete power section design for LightMeterV4.
Use this as the reference when working on the power schematic and test board.

---

## Power Path Overview

```
USB-C (5V VBUS)
    │
    ├──→ MCP73831 (charger) ──→ JST Battery connector (LiPo)
    │                                      │
    │                              P-ch MOSFET (reverse polarity + power path)
    │                                      │
    └──[1N5819]────────────────────────────┤
                                           │
                                     XC6220 LDO (Vin)
                                       CE tied to Vin
                                           │
                                       3.3V rail
                                           │
                              (ESP32, OLED, TSL2591 — future stages)
```

**Two paths to LDO Vin:**
- USB connected: VBUS → 1N5819 diode → LDO Vin (MOSFET OFF, battery isolated)
- USB disconnected: Battery → MOSFET Drain → LDO Vin (diode blocks reverse drain to VBUS)

**KiCad symbol used:** USB_C_Receptacle_PowerOnly_6P

---

## Stage 1 — USB-C Input

**KiCad symbol:** USB_C_Receptacle_PowerOnly_6P
**Pins:** VBUS, CC1, CC2, GND, SHIELD

**Connections:**
- VBUS → MCP73831 VDD + 1N5819 anode (to LDO Vin)
- CC1 → 5.1kΩ → GND
- CC2 → 5.1kΩ → GND
- GND → GND
- SHIELD → GND (metal shell, EMI shielding)
- D+, D- → not present on 6P power-only symbol (used for firmware flashing in full design)

**Why CC resistors:**
- Signal to USB host that device requests 5V power
- Both CC1 and CC2 needed — USB-C is reversible, pins swap on cable flip
- USB-C connector geometry prevents reverse polarity on VBUS/GND

---

## Stage 2 — MCP73831 Charger

**IC:** MCP73831T-2ACI/OT, SOT-23-5

**Connections:**
- VDD → VBUS (5V) + 4.7µF cap to GND
- VBAT → Battery+ (JST) + 4.7µF cap to GND
- PROG → 2kΩ → GND (sets charge current)
- STAT → 620Ω → LED → VBUS (charge status indicator)
- GND → GND

**Charge current formula:** I = 1000V / R_prog
- R = 2kΩ → I = 500mA

**STAT pin behavior:**
- Charging: STAT pulls low → LED ON
- Charge complete: STAT high-Z → LED OFF
- Fault: STAT pulses

**Note:** MCP73831 handles CC/CV charge profile only. It does NOT include battery protection.
Battery protection is handled by the protected LiPo cell's built-in PCM.

---

## Stage 3 — JST Battery Connector + Reverse Polarity Protection

**Connector:** JST-PH 2-pin (standard LiPo connector)

**Risk:** JST connector can be inserted backwards → destroys MCP73831, XC6220, ESP32.

**Protection circuit:** P-channel MOSFET + 1N5819 Schottky diode

```
Battery+ → Source → [P-ch MOSFET] → Drain → LDO Vin
               │
           [1N5819] ← anode from VBUS (5V)
               │
              Gate
               │
             10kΩ
               │
              GND
```

**MOSFET:** DMG2305UX, SOT-23

**Normal polarity, USB unplugged:**
- Source = 3.7–4.2V, Gate pulled low via 10kΩ → MOSFET ON ✅

**Reverse polarity:**
- Source = GND = Gate → MOSFET OFF → circuit protected ✅

**USB plugged in (power path management):**
- VBUS → 1N5819 → Gate (~4.7V)
- Gate (4.7V) > Source (4.2V max) → MOSFET OFF → battery isolated
- Circuit runs from VBUS via separate 1N5819 diode to LDO Vin
- Battery charges simultaneously via MCP73831
- Prevents backfeed from VBUS into battery

**Why 1N5819 and not a resistor on Gate:**
- MOSFET Gate draws zero current in steady state
- Resistor drop = I × R = 0 → no reliable voltage drop
- 1N5819 ~0.3V drop is fixed regardless of current
- Margin: Gate 4.7V vs battery max 4.2V = 0.5V headroom ✅
- 1N5819 S4 SOD-123 chosen for local availability

---

## Stage 3b — VBUS to LDO Vin path (second 1N5819)

When USB is plugged in and MOSFET is OFF, LDO Vin needs a power source.
A second 1N5819 connects VBUS directly to LDO Vin.

```
VBUS ──[1N5819]──→ LDO Vin
```

**Why a diode and not a direct wire:**
- Without diode: when USB unplugged, battery voltage sees a path to GND through VBUS wire
- Diode blocks reverse current — battery cannot drain through VBUS path
- 1N5819 drop: 5V - 0.3V = 4.7V at LDO Vin when on USB ✅ (within XC6220 1.6–6.0V range)

**Total 1N5819 count: 2** (one on MOSFET Gate, one on VBUS→LDO Vin path)

---

## Stage 4 — XC6220 LDO Regulator

**IC:** XC6220B331MR-G, SOT-23-5
**Output:** 3.3V fixed
**Input range:** 1.6–6.0V (covers VBUS-diode ~4.7V and battery 3.0–4.2V) ✅
**Quiescent current:** ~35µA

**Pins:** Vin, CE, GND, Vout

**Connections:**
- Vin → MOSFET Drain / 1N5819 cathode (from VBUS) + 10µF cap to GND
- CE → Vin (always enabled — no need to switch LDO on/off)
- GND → GND
- Vout → 3V3 net label + 22µF cap to GND + 100nF cap to GND

**CE pin:**
- CE high → LDO enabled
- CE low → LDO disabled
- Tied directly to Vin → always enabled whenever power is present
- No extra components needed

**Dropout voltage:** 20mV @ 100mA / 60mV @ 300mA
**Minimum input for 3.3V output:** 3.3V + 0.06V = 3.36V

**LiPo discharge headroom:**
- LiPo cutoff: ~3.0V (PCM disconnects)
- LDO starts drooping below 3.36V input — before PCM cuts off
- Gap handled by battery voltage monitor + firmware warning (see Stage 5)

**Decoupling (from datasheet recommendation):**
- Input: 10µF cap to GND (on Vin pin)
- Output: 22µF bulk + 100nF bypass to GND (on Vout pin)
- All caps placed as close as possible to LDO pins on PCB

---

## Stage 5 — Battery Voltage Monitor

**Circuit:** Resistor divider + RC filter from Battery+ to ESP32 ADC pin

```
Battery+ ──[R1 100kΩ]──┬── VBAT_DIV (ADC pin on ESP32)
                       │
                   [R2 320kΩ] ║ [100nF]  ← RC filter cap in parallel with R2
                       │
                      GND
```

**Values:**
- R1 = 100kΩ, R2 = 320kΩ
- Vout at 4.2V (full charge): 3.2V ✅ (within ESP32 ADC max 3.3V)
- Vout at 3.0V (cutoff): 2.29V
- Quiescent current: 4.2V / 420kΩ = ~10µA (negligible)

**RC filter cap (100nF across R2):**
- Filters high-frequency noise on ADC input
- Supplies ESP32 internal ADC sampling capacitor charge spike locally
- Battery voltage changes slowly — 100nF does not affect reading speed
- Standard best practice for any resistor divider feeding an ADC

**Net label:** VBAT_DIV — connects to ESP32 ADC pin in full schematic (Stage 4 firmware)

**Why not monitor LDO output:**
- LDO holds steady at 3.3V until it collapses — no gradual signal
- Battery voltage must be read directly (before LDO)

**Firmware behavior (TODO — Stage 12):**
- Read ADC on VBAT_DIV, calculate battery voltage
- Show low-battery warning on OLED
- Inhibit measurements below safe threshold
- Note: ESP32 ADC has known non-linearity — needs calibration in firmware

---

## Test Points (Power Test Board)

| # | Test Point | What to verify |
|---|-----------|----------------|
| TP1 | VBUS | 5V present after USB connection |
| TP2 | MCP73831 STAT | Charger operating correctly |
| TP3 | BAT+ | Battery voltage present |
| TP4 | MOSFET Drain | Battery voltage passes through MOSFET |
| TP5 | MOSFET Gate | High (~4.7V) when USB in, Low when on battery |
| TP6 | LDO output | Clean 3.3V |
| TP7 | Voltage divider midpoint | Scaled battery voltage (2.29–3.2V range) |

---

## Component List (Power Test Board)

| Component | Value / Part | Package | Qty | Notes |
|-----------|-------------|---------|-----|-------|
| USB-C connector | USB_C_Receptacle_PowerOnly_6P | — | 1 | SHIELD → GND |
| Resistor | 5.1kΩ | 0603 | 2 | CC1, CC2 pull-down |
| Schottky diode | 1N5819 S4 | SOD-123 | 2 | 1× Gate, 1× VBUS→LDO Vin |
| Charger IC | MCP73831T-2ACI/OT | SOT-23-5 | 1 | |
| Resistor (PROG) | 2kΩ | 0603 | 1 | Sets 500mA charge current |
| Capacitor (MCP VDD) | 4.7µF | 0603 | 1 | |
| Capacitor (MCP VBAT) | 4.7µF | 0603 | 1 | |
| LED (charge status) | Red | 0603 | 1 | |
| Resistor (LED) | 620Ω | 0603 | 1 | STAT→LED→VBUS |
| JST connector | 2-pin | JST-PH | 1 | |
| P-ch MOSFET | DMG2305UX | SOT-23 | 1 | |
| Resistor (Gate pull-down) | 10kΩ | 0603 | 1 | |
| LDO | XC6220B331MR-G | SOT-23-5 | 1 | CE tied to Vin |
| Capacitor (LDO Vin) | 10µF | 0603 | 1 | Datasheet recommendation |
| Capacitor (LDO Vout bulk) | 22µF | 0603 | 1 | |
| Capacitor (LDO Vout bypass) | 100nF | 0603 | 1 | |
| Resistor (divider R1) | 100kΩ | 0603 | 1 | Battery+ to VBAT_DIV |
| Resistor (divider R2) | 320kΩ | 0603 | 1 | VBAT_DIV to GND |
| Capacitor (ADC filter) | 100nF | 0603 | 1 | In parallel with R2 |
| Test point pads | — | — | 7 | See test point table |

**Total unique passives:** all 0603 — beginner-friendly soldering ✅
**1N5819 count updated to 2** — one for Gate control, one for VBUS→LDO Vin path
