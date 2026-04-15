# Lessons Learned

## What AI Did Well

### 1. Rapid Component Comparison
AI compared multiple options for every major component — charging ICs (CN3300 vs BQ25887 vs BQ25731), audio amplifiers (MAX98357A vs TAS5805M), IMUs (QMI8658C vs BMI270 vs LSM6DS3) — with comparison tables, pricing, and availability. What would take hours of datasheet reading happened in minutes.

### 2. Catching Design Errors
AI found 3 accidental shorts in the schematic (PM_VOut→3.3V, GPIO46→3.3V, GPIO35→3.3V) by analyzing ERC reports. Each would have cost $100-200 in board respins. AI also caught GPIO15/16 assignments that don't exist on PICO-1, and GPIO19/20 conflicts with USB.

### 3. Schematic File Analysis
AI parsed KiCad `.kicad_sch` files directly, tracking component count, net connections, and unconnected pins across 15+ revisions. This provided continuous "health checks" on the design as it evolved.

### 4. Documentation Generation
Complete hardware specification, IO map, BOM, ERC fix log, and firmware constraints document — all generated from the design conversations. Documentation that would normally be written after the design was created during the design.

### 5. Architecture Knowledge
AI explained MCU architectures (ARM vs RISC-V vs Xtensa), ESP32 family differences, communication protocols (I2C, SPI, I2S, Thread, Matter), and power management concepts. This knowledge transfer helped the engineer make informed decisions quickly.

## What AI Got Wrong

### 1. Pin Numbers
AI repeatedly guessed pin numbers instead of verifying against the datasheet. Examples:
- Said LNA_IN was Pin 56 (it's Pin 1 on PICO-1)
- Said XTAL_32K_P was Pin 32 (wrong)
- Multiple BME280/BME690 pinout corrections needed

**Lesson:** AI should never guess hardware pin numbers. Always say "verify in datasheet" when unsure.

### 2. Non-Existent SKU
AI initially provided detailed specs for "ESP32-S3FN16" — a chip that doesn't exist. The engineer caught it by checking the actual Espressif product lineup.

**Lesson:** AI can be confidently wrong about product availability. Always verify SKUs against manufacturer websites.

### 3. KiCad File Generation
AI attempted to generate a `.kicad_sch` file directly, but the syntax was wrong (comments not supported, incorrect structure). The format is too complex for reliable AI generation.

**Lesson:** AI is better at analyzing existing KiCad files than generating new ones. Let the engineer draw; let AI review.

### 4. Inconsistent Datasheet Information
AI gave conflicting information about BME280 vs BME690 pin compatibility — first saying they're compatible, then not, then compatible again.

**Lesson:** When AI contradicts itself, go to the datasheet. AI should flag uncertainty explicitly.

## What We'd Do Differently

1. **Establish pin verification protocol early** — "Never state a pin number without citing the datasheet page"
2. **Verify LCSC part numbers** — AI-generated BOM had estimated part numbers that weren't all correct
3. **Start with a reference design** — Using Espressif's reference schematic as a starting point would catch strapping pin issues earlier
4. **Define the PCB layout strategy before schematic** — Knowing dual-side SMT earlier would have influenced component selection

## The Bigger Insight

**AI's value in hardware design isn't replacing expertise — it's compressing learning curves and catching oversights.**

An experienced hardware engineer already knows ESP32 pin constraints by heart. But for an engineer learning a new chip family, AI provides an interactive datasheet that answers questions in context. And even experienced engineers make wiring mistakes in complex schematics — AI's systematic analysis catches what human eyes miss.

The best results came from treating AI as a **junior engineer who reads fast but needs supervision** — great at research, analysis, and documentation; needs checking on specific technical details.

## Quote

> *"大哥 您知道我打一次板子多少钱吗"*
> — Yan Cui, after AI guessed a wrong pin number
>
> Translation: "Dude, do you know how much one board run costs me?"

This became our north star: **Every AI recommendation should be evaluated through the lens of "would this mistake cost a board respin?"**

---

### Post-Publication Addition: The CLK-VSS Short (April 14, 2026)

During PCB routing, the engineer noticed that MicroSD Pin 5 (CLK) and Pin 6 (VSS/GND) appeared to be connected together in the schematic. AI analysis confirmed two parallel wires in that area.

**This is a silent killer:** ERC cannot catch this because both CLK and VSS are passive-type pins — KiCad considers connecting two passive pins legal. The schematic "looks fine" but the SD card would never work.

**Key lesson:** ERC catches pin-type conflicts, not logic errors. A clock signal shorted to ground is logically wrong but electrically "valid" to ERC. Always manually verify pin-by-pin connections for complex connectors (MicroSD, USB-C, FPC) against the datasheet.

> *"ERC 不是万能的 — CLK 接到 GND 这种逻辑错误只有人能抓。"*

---

### The Backwards MicroSD Slot (April 15, 2026)

After submitting Gerber files to JLCPCB, we realized the MicroSD card slot (J4) had its insertion opening facing the center of the board instead of the board edge. Cards would be physically impossible to insert.

**Both the engineer AND the AI reviewed multiple 3D renders without catching this.** The lesson: 3D renders show component placement clearly, but it's easy to overlook mechanical usability — does the card actually have room to slide in from the edge?

**Checklist addition:** For every connector, verify:
1. ✅ Electrical connections correct (pin mapping)
2. ✅ Footprint matches component
3. ✅ **Physical insertion direction faces board edge**

> *"For both of us" — Yan Cui, after realizing neither human nor AI caught the backwards card slot*
