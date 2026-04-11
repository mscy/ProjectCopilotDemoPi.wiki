# Development Journey

## Timeline

The entire project — from first conversation to ERC-clean schematic and PCB layout in progress — took **3 days** of active work.

### Day 1: Research & Architecture (April 9, 2026)

**The conversation started with a simple idea:** build a demo board to showcase AI-assisted hardware design for Microsoft colleagues.

#### Chip Selection
- AI compared ESP32-S3 vs C-series vs P4, explaining tradeoffs
- Engineer wanted bare ESP32-S3 chip; AI explained that requires ~40 external components
- AI recommended **ESP32-S3-PICO-1-N8R8** (SiP) — reduces to ~18 external components
- Engineer asked about "ESP32-S3FN16" → **AI discovered this SKU doesn't exist**, preventing wasted research

#### Feature Definition
Through conversation, we settled on:
- Bluetooth speaker (A2DP) + environmental monitoring
- 1.54" LCD (reusing proven ST7789 driver from a previous project)
- BME690 for air quality + BMI270 for motion
- MicroSD for offline music
- Rotary encoder for volume control
- USB-C charging with Li-Ion battery

#### Audio Research
- Compared MAX98357A, TAS5805M, and other amplifiers
- Discussed DRM limitations (Apple Music FairPlay vs Spotify Connect)
- Settled on MAX98357A — single chip, 3 external components, "good enough" audio

### Day 2: Schematic Design (April 10, 2026)

**15+ schematic revisions in a single day.**

#### Building Block by Block
The engineer drew each module in KiCad while AI provided:
- Pin connections (verified against datasheets)
- Component values (resistors, capacitors)
- Bus architecture guidance (separate SPI and I2C buses)

Modules added in order:
1. ESP32-S3-PICO-1 + power decoupling
2. USB-C + ESD protection
3. BQ24072 battery charger
4. TPS63001 buck-boost regulator
5. ST7789 LCD + backlight MOSFET
6. MAX98357A audio amplifier
7. BME690 environmental sensor
8. BMI270 IMU
9. MicroSD card slot
10. Rotary encoder + buttons
11. WS2812B + PWM LEDs
12. 32.768kHz RTC crystal
13. IPEX antenna connector
14. M5Stack-compatible Grove I2C port

#### GPIO Conflicts Caught
AI validated every GPIO assignment against the PICO-1 datasheet and caught:
- **GPIO15/16 don't exist** on PICO-1 (used internally for PSRAM) — were assigned to LCD
- **GPIO19/20 are USB** — were assigned to LCD backlight and DC
- Both reassigned before any board was made

#### Net Connectivity Tracking
AI parsed every `.kicad_sch` revision, tracking:
- Component count: 48 → 77 → 84
- Net labels: 14 → 34 → 36
- Single-point connections: 26 → 14 → 6 → 0
- Provided exact label names for each unconnected GPIO

### Day 3: ERC, Documentation & PCB Layout (April 11, 2026)

#### ERC Debugging
6 rounds of ERC analysis:

| Round | Messages | Key Fix |
|-------|----------|---------|
| 1 | 97 | Initial run |
| 2 | 96 | Fixed PM_VOut / +3.3V accidental short |
| 3 | 36 | Batch-fixed 80 off-grid warnings |
| 4 | 8 | Fixed GPIO46 / +3.3V short |
| 5 | 8 | Found GPIO35_SD_MOSI / +3.3V short |
| 6 | 7 | All clean (1 excluded PWR_FLAG false positive) |

**Three accidental shorts found and fixed before manufacturing** — each would have cost $100-200 in board respins.

#### Documentation Generated
- Complete IO Map (28 GPIOs + 2 spare)
- Hardware Resource Guide (17 chapters)
- AGENTS.md for Codex firmware development
- ERC Fix Log with root cause analysis
- BOM with component values and packages

#### PCB Layout Started
- 4-layer stackup configured (Top Signal → GND → 3.3V → Bottom Signal)
- Design rules set (Default + Power net classes)
- Board outline drawn (85×56mm, 3mm corner radius)
- M3 mounting holes placed and locked
- Inner layer copper pours (GND + 3.3V)
- Component placement in progress (dual-side SMT)

## Development Statistics

| Metric | Value |
|--------|-------|
| Schematic revisions analyzed by AI | 15+ |
| Components in final design | 84 |
| GPIO assignments validated | 28 |
| ERC errors caught | 3 critical shorts + 80 cosmetic |
| Documents generated | 6 |
| Git commits by AI (ChihuahuaChac) | 8+ |
| Total development time | ~3 days |

## What Made It Work

1. **Iterative conversation** — Not a one-shot prompt, but continuous back-and-forth over days
2. **Real schematic files** — AI parsed actual KiCad files, not just descriptions
3. **Datasheet verification** — AI learned (sometimes the hard way) to say "verify in datasheet" instead of guessing
4. **Mistake tolerance** — AI got pin numbers wrong several times; the engineer caught them; both learned from it
5. **Clear separation** — Engineer makes decisions and draws schematics; AI provides analysis, catches errors, and generates documentation
