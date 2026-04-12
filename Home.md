# CopilotDemoPi Wiki

Welcome to the **CopilotDemoPi** project wiki — a hardware product designed collaboratively by a human engineer and an AI assistant.

## Today's Progress (April 12, 2026)

### Top Side
![PCB Top](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_top_WIP.jpg)

### Bottom Side
![PCB Bottom](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_bottom_WIP.jpg)

*Dual-side SMT layout — 56/84 components placed (67%)*

**Completed today:**
- ✅ Dual-side SMT layout in progress
- ✅ Top: ESP32, USB-C, encoder, IPEX, LEDs, Grove I2C, charger
- ✅ Bottom: MicroSD, MAX98357A, speaker connector, LCD FPC, battery
- ✅ SDD (Spec Driven Development) document published
- ✅ TEMU presentation prepared with Copilot pitch flow

**Yesterday (April 11):**
- ✅ ERC clean (97 → 7 messages, 3 critical shorts caught)
- ✅ PCB board outline + M3 mounting holes
- ✅ 4-layer stackup + design rules configured
- ✅ Inner layer copper pours (GND + 3.3V)
- ✅ BOM, hardware-expert subagent, all docs published
- ✅ GitHub repo live, wiki created, ChihuahuaChac account active

**Next:**
- Place remaining 28 components
- Route all traces (power first, then signals)
- Top/Bottom copper pour (GND)
- DRC → Gerber → Order from JLCPCB

---

## Navigation

- [Project Background](Project-Background) — Why this project exists
- [Board Features](Board-Features) — What the PCB does
- [Development Journey](Development-Journey) — How we built it, step by step
- [Hardware Architecture](Hardware-Architecture) — Technical deep dive
- [Lessons Learned](Lessons-Learned) — What we learned along the way
