# CopilotDemoPi Wiki

Welcome to the **CopilotDemoPi** project wiki — a hardware product designed collaboratively by a human engineer and an AI assistant.

By Cysoft and Chac

---

## Daily Progress Log

### April 16, 2026 — CopilotDemoPi Ordered + Chac 3.0 Bug Found & Fixed

- ✅ **CopilotDemoPi JLCPCB SMT 审核通过 → 正式下单生产！** 🎉
- ✅ PCB + SMT 贴片同时下单
- ✅ U1(BME690), U2(ESP32-S3-PICO-1), U7(BMI270) 外购中

**Chac 3.0:**
- ⚠️ 板子到手后 TPS63001 发烫！
- 🔍 **AI 排查出根因：PM_VOut 网络被合并到 +3.3V**
  - BQ24072 OUT (4.2-5V) 直接灌到 ESP32（最大 3.6V）
  - TPS63001 VIN=VOUT 不稳压，和 BQ24072 输出打架 → 发烫
- ✅ 原理图 + PCB 已修复，PM_VOut 独立网络确认
- ✅ 准备重新打板

**Mountain VM 托管:**
- ✅ Azure 跨 tenant 登录成功（Jessica 的 JessClaw 订阅）
- ✅ 每小时 cron 监控：SSH 检查 + Azure VM 状态
- ✅ Gateway 挂了自动重启，VM 关机可通过 Azure API 重启
- ✅ Refresh token 90 天有效，自动续期

**Next:**
- 等 CopilotDemoPi 板子到货
- Chac 3.0 重新打板
- LCD 转接板设计（ST7789 8pin + 3.5" 24pin，M5Stack 主控）

---


### April 15, 2026 — DRC PASSED! Ready for Fabrication! 🎉

#### Top Side
![PCB Top](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_top_FINAL.jpg)

#### Bottom Side
![PCB Bottom](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_bottom_FINAL.jpg)

*FINAL — DRC clean, silkscreen complete, ready for production!*
*"CuiYan and Chac @ChihuahuaChac" engraved on the back 🐕❤️*

- ✅ **ALL traces routed** — 0 unconnected pads!
- ✅ **Copper pour complete** — GND on Top/Bottom
- ✅ **DRC passed** — 0 errors, 8 warnings (all benign)
- ✅ CLK-VSS short caught during manual review (ERC can't detect this!)
- ✅ USB differential pair net names updated
- ✅ GND via stitching on USB-C shield
- ✅ Dual-side routing with layer transitions
- ✅ Final silkscreen added — "CuiYan and Chac @ChihuahuaChac" on back!
- ✅ Final schematic PDF uploaded to GitHub
- ✅ BOM exported from KiCad (84 components, 48 line items)
- ✅ Firmware Development Plan published (3 phases, 14 days)
- ✅ **Gerber submitted to JLCPCB!**
- ⚠️ JLCPCB flagged: copper pour clearance < 0.09mm in some areas
- ⚠️ MicroSD card slot (J4) reversed — insertion faces board center, not edge
- ✅ [Issue #1](https://github.com/mscy/ProjectCopilotDemoPi/issues/1) filed — fix in progress
- ✅ U1 (BME690), U2 (ESP32-S3-PICO-1), U7 (BMI270) ordered separately
- ✅ XChat (Musk's messaging app) launches Apr 17 — available in China App Store!

**✅ Gerber exported → Uploaded to JLCPCB → ORDER PLACED!**
*⚠️ JLCPCB flagged: min trace width/clearance < 0.09mm in some areas*
*Fix: widen traces near QFN pads → re-export Gerber → resubmit*
*U1 (BME690), U2 (ESP32-S3-PICO-1-N8R8), U7 (BMI270) sourced separately*

**🎉 From concept to fabrication-ready in 5 days!**

---


### April 14, 2026 — Routing In Progress

#### Top Side
![PCB Top](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_top_Apr14.jpg)

#### Bottom Side
![PCB Bottom](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_bottom_Apr14.jpg)

*PCB routing ~50% complete — 466+ traces, multiple vias*

- ✅ Power routing started (5V, PM_VOut, 3.3V, Bat+)
- ✅ USB-C area routed with GND via stitching
- ✅ Dual-side routing with layer transitions
- ✅ USB differential pair discussed (net names updated)
- ✅ TEMU presentation feedback — successful!

**Next:** Complete remaining ~47 nets → Copper pour → DRC → Gerber

---


### April 13, 2026 — Layout Complete + TEMU Presentation

#### Top Side
![PCB Top](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_top_Apr13.jpg)

#### Bottom Side
![PCB Bottom](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_bottom_Apr13.jpg)

*All 88 components placed — 64 top, 20 bottom, 0 outside board*

- ✅ **ALL components placed inside board** — layout complete!
- ✅ Top: MCU, USB-C, sensors (BME690, BMI270), IPEX antenna, encoder, LEDs, Grove ports
- ✅ Bottom: TPS63001 power, MAX98357A audio, LCD FPC, MicroSD, battery, speaker
- ✅ Schematic final review passed (88 components, 36 nets, 0 issues)
- ✅ J6 upgraded to HY2.0-4P (M5Stack Port B compatible)
- ✅ PCB logo designed (CopilotDemoPi + paw print 🐾)
- ✅ **TEMU Copilot presentation — successful!** 🎉
- ✅ Full backup to Mac Mini

**Next:** Route traces → Copper pour → DRC → Gerber → Order from JLCPCB

---

### April 12, 2026 — PCB Layout Started (Dual-Side)

#### Top Side
![PCB Top Apr12](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_top_Apr12.jpg)

#### Bottom Side
![PCB Bottom Apr12](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_bottom_Apr12.jpg)

*Dual-side SMT layout — 56/84 components placed (67%)*

- ✅ Dual-side SMT layout in progress
- ✅ Top: ESP32, USB-C, encoder, IPEX, LEDs, Grove I2C, charger
- ✅ Bottom: MicroSD, MAX98357A, speaker connector, LCD FPC, battery
- ✅ SDD (Spec Driven Development) document published
- ✅ TEMU presentation prepared with Copilot pitch flow

---

### April 11, 2026 — ERC Clean + GitHub Launch

![PCB Apr 11](https://raw.githubusercontent.com/mscy/ProjectCopilotDemoPi/main/Hardware/CopilotDemoPi_PCB_top_Apr11.jpg)

- ✅ ERC debugging: 97 → 7 messages (3 critical shorts caught before manufacturing)
- ✅ PCB board outline (85×56mm) + M3 mounting holes
- ✅ 4-layer stackup configured (Top Signal → GND → 3.3V → Bottom Signal)
- ✅ Design rules set (Default + Power net classes)
- ✅ Inner layer copper pours (GND + 3.3V)
- ✅ Component placement started
- ✅ GitHub repo live: [ProjectCopilotDemoPi](https://github.com/mscy/ProjectCopilotDemoPi)
- ✅ ChihuahuaChac GitHub account created — AI's first commit! 🐕
- ✅ BOM published (84 components)
- ✅ hardware-expert subagent added for Claude Code
- ✅ Complete wiki created (5 pages)
- ✅ ERC Fix Log documented

---

### April 10, 2026 — Schematic Complete

- ✅ Full schematic drawn in KiCad (84 components, 36 nets)
- ✅ 15+ schematic revisions reviewed by AI
- ✅ GPIO assignments validated against PICO-1 datasheet
- ✅ GPIO15/16 conflict caught (don't exist on PICO-1)
- ✅ GPIO19/20 USB conflict caught and fixed
- ✅ All 36 nets connected (0 single-point connections)
- ✅ BMI270 IMU added
- ✅ MicroSD card slot added
- ✅ 3× PWM demo LEDs added
- ✅ I2C pull-up resistors added
- ✅ Hardware Resource Guide generated (17 chapters)
- ✅ AGENTS.md generated for Codex firmware development

---

### April 9, 2026 — Project Kickoff

- ✅ Project concept defined: smart Bluetooth speaker + environmental monitoring
- ✅ Chip selected: ESP32-S3-PICO-1-N8R8 (SiP, all-in-one)
- ✅ Board size: 85×56mm (Raspberry Pi form factor), 4-layer
- ✅ Feature set finalized: BT audio, LCD, sensors, MicroSD, encoder, USB-C charging
- ✅ Component selection: MAX98357A, BME690, BMI270, ST7789, BQ24072, TPS63001
- ✅ AI-assisted architecture research (ESP32 family comparison, MCU architectures)
- ✅ Project named: **CopilotDemoPi**

---

## Navigation

- [Project Background](Project-Background) — Why this project exists
- [Board Features](Board-Features) — What the PCB does
- [Development Journey](Development-Journey) — How we built it, step by step
- [Design Process](Design-Process) — ERC, DRC, layout, and routing in detail
- [Hardware Architecture](Hardware-Architecture) — Technical deep dive
- [Lessons Learned](Lessons-Learned) — What we learned along the way
