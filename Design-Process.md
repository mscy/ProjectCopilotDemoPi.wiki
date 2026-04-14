# Design Process: From Concept to Fabrication

> CopilotDemoPi was designed from scratch in 5 days (April 9-15, 2026) by a hardware engineer (Yan Cui) with AI assistance (Chac 🐕).

---

## Timeline Overview

| Day | Date | Phase | Key Achievement |
|-----|------|-------|-----------------|
| 1 | Apr 9 | Architecture | Chip selection, feature definition, project named |
| 2 | Apr 10 | Schematic | 88 components, 36 nets, 15+ revisions reviewed by AI |
| 3 | Apr 11 | ERC + GitHub | ERC clean (97→7), GitHub repo launched, documentation complete |
| 4 | Apr 12-13 | PCB Layout | All 88 components placed (64 top, 20 bottom), TEMU presentation |
| 5 | Apr 14-15 | Routing + DRC | All traces routed, copper pour, DRC passed — ready for fabrication |

---

## Schematic Design Process

### Methodology
The schematic was built module-by-module, with AI reviewing each revision:

1. Place IC → immediately add decoupling capacitors
2. Connect pins using net labels (not direct wires for distant connections)
3. AI parses `.kicad_sch` file after each revision to track:
   - Component count progression
   - Net label connectivity (single-point detection)
   - GPIO assignment validation against PICO-1 datasheet

### Module Addition Order
1. ESP32-S3-PICO-1-N8R8 (MCU core)
2. USB-C + TPD2EUSB30A (ESD protection)
3. BQ24072RGT (battery charger)
4. TPS63001 (buck-boost regulator)
5. ST7789 LCD (1.54" display)
6. MAX98357A (I2S audio amplifier)
7. BME690 (environmental sensor)
8. BMI270 (6-axis IMU)
9. MicroSD card slot
10. Rotary encoder + buttons
11. WS2812B + 3× PWM LEDs
12. 32.768kHz crystal (RTC)
13. IPEX antenna connector
14. M5Stack-compatible Grove ports (I2C + GPIO)

### GPIO Assignment Challenges

| Issue | How Caught | Impact if Missed |
|-------|-----------|-----------------|
| GPIO15/16 assigned to LCD — **don't exist on PICO-1** | AI validated against datasheet | Board wouldn't work |
| GPIO19/20 assigned to LCD — **reserved for USB** | AI flagged USB conflict | No USB programming |
| GPIO45 with I2C pull-up — **would change VDD_SPI to 1.8V** | AI warned about strapping pin | Flash/PSRAM failure |

---

## ERC (Electrical Rules Check) — Detailed Analysis

### What ERC Catches
- Pin type conflicts (output vs output, undriven inputs)
- Unconnected pins
- Multiple net names on same wire
- Power pin conflicts

### What ERC CANNOT Catch
- Logic errors (CLK shorted to GND is "electrically valid" but functionally wrong)
- Wrong GPIO assignments (ERC doesn't know PICO-1's pin availability)
- Missing pull-up resistors
- Incorrect component values

### ERC Debugging History

#### Round 1: 97 messages (2 errors, 95 warnings)
**Root cause:** First run on complete schematic.
- 80+ `endpoint_off_grid` warnings from manual component placement
- 2 `pin_to_pin` errors: PWR_FLAG false positives

#### Round 2: 96 messages (1 error, 95 warnings)
**Fixed:** PM_VOut accidentally shorted to +3.3V rail.
- This was **critical** — BQ24072 output (up to 5V) directly connected to 3.3V-only devices
- Would have destroyed ESP32 on first power-up
- Detected via `[multiple_net_names]: Both +3.3V and PM_VOut are attached to the same items`

#### Round 3: 36 messages (2 errors, 34 warnings)
**Fixed:** Batch-fixed 80 off-grid warnings using KiCad's Align to Grid function.
- Changed grid to 50mil (1.27mm)
- Selected all → Right-click → Align to Grid

#### Round 4: 8 messages (1 error, 7 warnings)
**Fixed:** GPIO46_Ext accidentally shorted to +3.3V.
- Detected via `[multiple_net_names]: Both +3.3V and GPIO46_Ext are attached to the same items`
- Caused by a stray wire crossing a power trace

#### Round 5: 8 messages (1 error, 7 warnings)
**Found:** GPIO35_SD_MOSI accidentally shorted to +3.3V.
- MicroSD MOSI data line crossed over a +3.3V trace, creating unintended junction
- Would have prevented all SD card communication
- AI identified the exact crossing point from schematic screenshot

#### Round 6: 7 messages (1 error, 6 warnings) ✅ FINAL
**Status:** Clean.
- 1 error: PWR_FLAG false positive (excluded)
- 6 warnings: all reviewed and accepted (net name aliases, pin type mismatches by design)

### ERC Summary

| Metric | Value |
|--------|-------|
| Total ERC rounds | 6 |
| Starting violations | 97 |
| Final violations | 7 (1 excluded error + 6 accepted warnings) |
| **Critical shorts found** | **3** (PM_VOut→3.3V, GPIO46→3.3V, GPIO35→3.3V) |
| Estimated cost saved | **$300-600** (3 board respins avoided) |

---

## DRC (Design Rules Check) — Detailed Analysis

### What DRC Catches
- Trace clearance violations
- Drill hole size violations
- Unconnected pads (ratsnest)
- Track width violations
- Copper-to-edge clearance
- Silkscreen overlap with pads

### What DRC CANNOT Catch
- Incorrect net assignments (wrong pin connected to wrong signal)
- Missing components
- Thermal issues (inadequate copper pour for heat dissipation)
- Signal integrity problems (impedance mismatch, crosstalk)

### DRC Round 1: 13 violations (4 errors, 9 warnings)

#### Errors (4) — All Same Root Cause
```
[drill_out_of_range]: Hole size 0.2mm < minimum 0.3mm
Location: U4 (TPS63001) thermal vias (Pad 11)
```
**Root cause:** TPS63001 footprint has 0.2mm thermal vias for the exposed pad, but board setup required minimum 0.3mm.
**Fix:** Changed board minimum drill to 0.2mm (JLCPCB supports 0.2mm).

#### Warnings (9)
| Warning | Count | Action |
|---------|-------|--------|
| `track_dangling` (unconnected track ends) | 4 | Deleted stray track segments |
| `lib_footprint_mismatch` | 1 | Ignored — footprint was intentionally modified |
| `text_height` (silkscreen text too small) | 3 | Cosmetic only, ignored |
| `silk_over_copper` | 1 | Cosmetic only, ignored |

### DRC Round 2: 8 violations (0 errors, 8 warnings) ✅ FINAL

All 4 errors fixed. Remaining 8 warnings are all benign:

| Warning | Count | Status |
|---------|-------|--------|
| `lib_footprint_mismatch` | 4 | Accepted — footprints intentionally modified |
| `text_height` | 3 | Accepted — cosmetic |
| `silk_over_copper` | 1 | Accepted — cosmetic |

### DRC Summary

| Metric | Value |
|--------|-------|
| DRC rounds | 2 |
| Starting violations | 13 |
| Final violations | 8 (all accepted warnings) |
| **Errors remaining** | **0** |
| **Unconnected pads** | **0** |

---

## Post-ERC Discovery: The Silent CLK-VSS Short

During PCB routing (after ERC was already clean), the engineer noticed that MicroSD Pin 5 (CLK) and Pin 6 (VSS/GND) appeared connected in the schematic.

**Why ERC didn't catch it:** Both CLK and VSS are passive-type pins. KiCad considers connecting two passive pins legal — there's no electrical rule violation, just a logic error.

**Impact:** SD card would never communicate. CLK permanently grounded = no clock signal = no data transfer.

**Fix:** Separated the wires in the schematic, verified pin-by-pin in PCB netlist.

**Lesson:** ERC is necessary but not sufficient. Manual pin-by-pin verification against datasheets is essential for complex connectors (MicroSD, USB-C, FPC).

---

## PCB Layout Process

### Stackup
| Layer | Function |
|-------|----------|
| F.Cu | Signal + top components (64 parts) |
| In1.Cu | GND plane (continuous) |
| In2.Cu | 3.3V power plane |
| B.Cu | Signal + bottom components (20 parts) |

### Layout Strategy
1. Board outline first (85×56mm, 3mm corners)
2. M3 mounting holes locked in position
3. Inner layer copper pours (GND + 3.3V) done early
4. Large components placed first, decoupling caps immediately after
5. Connectors on board edges
6. Sensitive components (IMU) away from noise sources
7. Dual-side SMT: top for user-facing, bottom for support circuits

### Routing Strategy
1. Power traces first (0.5mm width for 5V/Bat+, 0.3mm for 3.3V)
2. USB D+/D- (parallel, matched length)
3. SPI signals (LCD, MicroSD)
4. I2S audio
5. I2C sensor bus
6. GPIO (buttons, encoder, LEDs)
7. GND last (copper pour handles it)

### Key Routing Decisions
- **GND not manually routed** — handled entirely by copper pour on F.Cu, B.Cu, and In1.Cu plane
- **3.3V via stitching** — via to In2.Cu power plane instead of long traces
- **USB-C shield** — GND via array under shield pad for EMI
- **No signals on inner layers** — In1/In2 reserved exclusively for power/ground planes

---

## Final Board Statistics

| Metric | Value |
|--------|-------|
| Board size | 85 × 56 mm |
| Layers | 4 |
| Components | 88 (64 top + 20 bottom + 4 mounting holes) |
| Nets | 36 (+ power/ground) |
| Traces | 643+ |
| Vias | Multiple (layer transitions + GND stitching) |
| DRC errors | 0 |
| Unconnected pads | 0 |
| ERC errors caught pre-fab | 3 critical shorts |
| DRC errors caught pre-fab | 4 drill violations |
| Manual review catches | 1 silent CLK-VSS short |
| Design time | 5 days |

---

*CopilotDemoPi Design Process Documentation*
*by Cysoft & Chac 🐕 | April 2026*
