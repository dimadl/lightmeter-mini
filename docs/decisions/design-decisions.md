# Design Decisions Log

This file records every significant design choice — what was chosen, what was rejected, and why.
This is invaluable when you revisit the project months later and wonder "why did I do it this way?"

---

## DD-001 — MCU: ESP32-S3-MINI-1 over ESP32-WROOM-32

**Chosen:** ESP32-S3-MINI-1  
**Rejected:** ESP32-WROOM-32  
**Date:** 2026-10-28

**Reason:**
ESP32-S3 has native USB built into the silicon. This allows USB-C to flash firmware directly
without a separate USB-to-UART bridge IC (e.g. CP2102 or CH340). For a space-constrained
hot shoe design, eliminating that extra chip is a meaningful win.

WROOM-32 requires an external bridge chip for USB flashing, adding cost, space, and complexity.

---

## DD-002 — Charger IC: MCP73831 over TP4056

**Chosen:** MCP73831T-2ACI/OT  
**Rejected:** TP4056  
**Date:** 2026-10-28

**Reason:**
MCP73831 has a cleaner application circuit, is better documented, and comes in SOT-23-5
which is easier to solder than TP4056's SOP-8. Both are single-cell LiPo chargers.
TP4056 is cheaper but older and slightly bulkier.

**Note:** Neither IC includes battery protection. A separate protection IC (DW01A) is required.

---

## DD-003 — LDO Regulator: XC6220 over AMS1117-3.3

**Chosen:** XC6220B331MR-G  
**Rejected:** AMS1117-3.3  
**Date:** 2026-10-28

**Reason:**
AMS1117 has a quiescent current of ~5mA — constantly wasted even when the system is idle.
XC6220 has ~35µA quiescent current, roughly 140x less. For a battery-powered device,
this directly translates to longer battery life.

AMS1117 also requires a minimum load to regulate properly. XC6220 does not.

---

## DD-004 — Metering mode: Reflective over Incident

**Chosen:** Reflective (point sensor at scene)  
**Rejected:** Incident (dome diffuser on sensor)  
**Date:** 2026-10-28

**Reason:**
Incident metering requires a physical dome diffuser positioned to catch the light falling
on the subject — more accurate but more complex mechanically.

Reflective metering points the sensor at the scene and measures reflected light — simpler,
no moving parts, integrates cleanly into a hot shoe mount that faces forward.

For a first project and typical street/landscape photography use case, reflective is sufficient.

---

## DD-005 — Light Sensor: TSL2591 over BH1750 / OPT3001

**Chosen:** TSL2591  
**Rejected:** BH1750, OPT3001  
**Date:** 2026-10-28

**Reason:**
TSL2591 has a dynamic range of 188µLux to 88,000 Lux — far wider than BH1750 (1–65535 Lux).
Photography exposure calculation needs to handle deep shadow to bright sunlight, so wide
dynamic range is critical.

OPT3001 is good but less documented in the hobbyist ecosystem.

TSL2591 has solid Arduino/ESP32 library support and is commonly used in DIY light meters.

---

## DD-006 — UI: 2 buttons over rotary encoder or more buttons

**Chosen:** 2 tactile buttons  
**Rejected:** Rotary encoder, 3+ buttons  
**Date:** 2026-10-28

**Reason:**
Hot shoe form factor is very small. A rotary encoder takes significant PCB area and height.
3+ buttons require more PCB space and more GPIO pins.

2 buttons (measure/confirm + mode/change) can handle all required interactions with
short press / long press logic in firmware, keeping the PCB compact.

---

## DD-007 — Battery protection: protected LiPo cell, no discrete protection circuit

**Chosen:** Protected LiPo cell (built-in PCM)
**Rejected:** Bare LiPo cell + discrete DW01A protection IC
**Date:** 2026-10-28

**Reason:**
A protected LiPo cell has an integrated PCM (Protection Circuit Module) that handles:
- Overcharge protection
- Over-discharge cutoff (typically ~2.5–3.0V)
- Short circuit protection

This eliminates the need for a discrete DW01A + 8205A FET combo, saving PCB space and
reducing schematic complexity. Acceptable tradeoff for this form factor.

**Note:** The PCM does NOT regulate charge current. The MCP73831 charger IC still handles
the correct CC/CV charge profile. Both are needed.

---

## DD-008 — Battery voltage monitor: resistor divider to ADC pin

**Chosen:** Resistor divider (R1=100kΩ, R2=320kΩ) from battery+ to ESP32 ADC pin
**Rejected:** Monitoring LDO output voltage
**Date:** 2026-10-28

**Reason:**
The LDO output holds steady at 3.3V until it collapses — it gives no gradual signal of
battery depletion. Monitoring it would only detect brownout, not low battery.

The battery voltage must be monitored directly (before the LDO) to get a useful reading.

**Divider values:**
- R1 = 100kΩ (top, battery+ to ADC pin)
- R2 = 320kΩ (bottom, ADC pin to GND)
- Vout at 4.2V (full): 3.2V → within ESP32 ADC range (max 3.3V) ✅
- Vout at 3.0V (cutoff): 2.29V
- Quiescent current: ~10µA (negligible on a 500–1000mAh cell)

**Firmware note (TODO):** ESP32 ADC has a known non-linearity quirk that needs compensation
in firmware. To be addressed in Stage 12 (bring-up & firmware).

**Behavior:** Firmware reads ADC, calculates battery voltage, shows low-battery warning on
OLED display and inhibits measurements below safe threshold — before the PCM forces a
hard cutoff.

---

## DD-009 — ESP32-S3 decoupling strategy

**Chosen:** 22µF bulk cap + 100nF high-frequency cap on VDD pins
**Date:** 2026-10-28

**Reason:**
Two capacitor values are needed because they handle different frequency ranges:
- 100nF — low inductance, responds instantly to high-frequency switching spikes
- 22µF — bulk storage, handles slower current demand changes

The ESP32-S3-MINI-1 module has internal decoupling caps under the shield, but external
caps are still required. PCB traces between LDO and module have resistance/inductance —
external caps absorb voltage spikes locally before they reach the module.

Both caps placed as close as possible to the VDD pins on the PCB.

---

## DD-010 — ESP32-S3 boot circuit: GPIO0 + EN pin

**Chosen:** 10kΩ pull-up on GPIO0, mode/change button pulls GPIO0 low for download mode. 10kΩ pull-up + 100nF cap on EN pin.
**Date:** 2026-10-28

**GPIO0 strapping pin:**
- High at boot → normal firmware boot
- Low at boot → download mode (firmware flashing)
- 10kΩ pull-up to 3.3V ensures reliable normal boot by default
- mode/change UI button doubles as BOOT button (held during power-on = download mode)
- measure/confirm button NOT used — it's the primary action button, too risky for accidental download mode trigger
- During normal operation, GPIO0 strapping function is irrelevant — firmware treats it as a regular GPIO

**EN pin:**
- Must be held high for chip to run
- 10kΩ pull-up to 3.3V keeps chip enabled by default
- 100nF cap to GND creates RC delay — slows EN pin rise at power-on, ensuring 3.3V rail
  is stable before chip starts booting (power-on reset circuit)

**No dedicated RESET button:**
- Unplugging USB-C resets the chip — sufficient for development
- Saves PCB space on compact hot shoe form factor

---

## DD-011 — USB-C connector wiring

**Chosen:** Direct connection of D+/D- to ESP32-S3 native USB pins. CC1/CC2 pulled to GND via 5.1kΩ resistors.
**Date:** 2026-10-28

**Connections:**
- VBUS → MCP73831 charger input
- D- → GPIO19
- D+ → GPIO20
- CC1 → 5.1kΩ → GND
- CC2 → 5.1kΩ → GND
- GND → GND

**Reason:**
ESP32-S3 native USB eliminates the need for a USB-to-UART bridge IC (confirmed DD-001).

CC resistors (5.1kΩ to GND) signal to the USB host that this is a device requesting 5V
power. Both CC1 and CC2 need resistors because USB-C is reversible — when cable is flipped,
CC1 and CC2 swap roles. A resistor on only one pin would fail in one cable orientation.

USB-C connector geometry prevents reverse polarity on VBUS/GND — not a risk here.

---

## DD-012 — Reverse polarity protection + power path management: P-channel MOSFET

**Chosen:** P-channel MOSFET (e.g. DMG2305UX, SOT-23) + 1N5819 Schottky diode (SOD-123) from VBUS to Gate
**Rejected:** Series Schottky diode on battery rail
**Date:** 2026-10-28

**Reason:**
JST battery connector can be plugged in backwards, potentially destroying MCP73831,
XC6220, and ESP32 simultaneously. Protection is necessary.

Series Schottky diode on battery rail rejected — 0.3V forward drop is unacceptable given
tight LDO headroom (LiPo min 3.0V, LDO needs 3.36V). Would reduce usable battery life
and cause premature LDO dropout.

P-channel MOSFET has near-zero on-resistance (milliohm range) → negligible voltage drop.

**Circuit:**
```
Battery+ → Source → [P-ch MOSFET] → Drain → LDO input
               │
           [1N5819] ← Schottky diode from VBUS (5V)
               │
              Gate
               │
             10kΩ
               │
              GND
```

**Normal polarity, USB unplugged:**
- Source high (3.7–4.2V), Gate pulled low via 10kΩ → MOSFET ON → battery powers circuit ✅

**Reverse polarity:**
- Source = GND = Gate → MOSFET OFF → circuit protected ✅

**USB plugged in (power path management):**
- VBUS (5V) → 1N5819 → Gate (~4.7V after ~0.3V diode drop)
- Gate (4.7V) > Source (4.2V max) → MOSFET OFF → battery isolated
- Circuit powered from VBUS through LDO directly
- MCP73831 charges battery simultaneously
- Prevents uncontrolled backfeed from VBUS into battery through MOSFET body diode

**Why Schottky diode and not a resistor on Gate:**
- MOSFET Gate draws zero current in steady state (Gate is a capacitor, not resistive)
- Resistor drop = I × R = 0 → no voltage drop → unreliable Gate control
- 1N5819 ~0.3V drop is fixed regardless of current — reliable in all conditions
- Gives 0.5V margin between Gate (4.7V) and max battery voltage (4.2V)
- 1N4007 (standard silicon, ~0.7V drop) also works but leaves only 0.1V margin

**Component selected:** 1N5819 S4 SOD-123 — chosen for local availability

**Power path summary:**
- USB connected: VBUS (5V) → LDO → 3.3V rail (battery isolated, charging via MCP73831)
- USB disconnected: Battery → MOSFET → LDO → 3.3V rail
- XC6220 input range 1.6–6.0V covers both VBUS (5V) and battery (3.0–4.2V) ✅
