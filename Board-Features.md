# Board Features

## What Is CopilotDemoPi?

A **smart Bluetooth speaker with environmental monitoring**, built on the ESP32-S3 platform, in a Raspberry Pi form factor (85 × 56mm).

It's designed to showcase multiple hardware subsystems in a single board — giving plenty of surface area for demonstrating AI-assisted design across different engineering domains.

## Feature Overview

| Feature | Component | What It Does |
|---------|-----------|-------------|
| 🔊 **Audio** | MAX98357A + 8Ω speaker | Bluetooth A2DP receiver — phone streams music, board plays it |
| 🌡️ **Environment** | BME690 | Temperature, humidity, barometric pressure, and VOC/IAQ air quality index |
| 📐 **Motion** | BMI270 | 6-axis IMU (accelerometer + gyroscope) for orientation and gesture detection |
| 📺 **Display** | ST7789 1.54" LCD | 240×240 color display for UI, sensor readings, and album art |
| 🎛️ **Control** | Rotary encoder + buttons | Physical volume control, mode switching, and menu navigation |
| 💾 **Storage** | MicroSD slot | Offline music playback and data logging |
| 🔋 **Battery** | BQ24072 + TPS63001 | Li-Ion charging via USB-C with buck-boost regulation to 3.3V |
| 📡 **Wireless** | WiFi 802.11n + BLE 5.0 | Bluetooth audio streaming, WiFi for future OTA and cloud features |
| 💡 **LED** | WS2812B + 3× PWM LEDs | Status indication and PWM demo outputs |
| ⏰ **RTC** | 32.768kHz crystal | Accurate deep sleep timing for battery-powered operation |
| 🔌 **Expansion** | M5Stack-compatible Grove I2C | Plug in any M5Stack Unit sensor module |
| 🧪 **Test Points** | 0Ω jumpers + GPIO header | PPK II power profiling and oscilloscope access |

## Technical Specifications

| Parameter | Value |
|-----------|-------|
| MCU | ESP32-S3-PICO-1-N8R8 (dual-core 240MHz, 8MB Flash, 8MB PSRAM) |
| PCB Size | 85 × 56 mm (Raspberry Pi form factor) |
| Layers | 4 (Top Signal → GND → 3.3V → Bottom Signal) |
| Assembly | Dual-side SMT |
| Components | 84 |
| Power Input | USB-C (5V) |
| Battery | 1S Li-Ion (3.7V, JST-PH connector) |
| Mounting | 4× M3 holes |
| Antenna | External 2.4GHz via IPEX/U.FL connector |

## Why These Features?

Each subsystem was chosen to demonstrate a different aspect of AI-assisted hardware design:

- **Audio** → I2S bus design, amplifier selection, speaker matching
- **Sensors** → I2C bus architecture, address conflict avoidance, pull-up calculation
- **Display** → SPI interface, backlight PWM, MOSFET gate drive
- **Power** → Charging IC selection, buck-boost regulation, deep sleep optimization
- **Storage** → SPI mode MicroSD, voltage level considerations
- **Wireless** → Antenna placement, RF keep-out zones, strapping pin awareness

Together, they create a board complex enough to be interesting, but focused enough to be built and debugged in a reasonable timeframe.
