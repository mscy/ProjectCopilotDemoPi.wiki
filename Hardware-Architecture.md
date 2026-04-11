# Hardware Architecture

## System Block Diagram

```
                         USB-C (5V)
                            │
                      ┌─────┴─────┐
                      │ BQ24072   │──→ 1S Li-Ion Battery
                      │ Charger   │
                      └─────┬─────┘
                            │ PM_VOut
                      ┌─────┴─────┐
                      │ TPS63001  │──→ 3.3V System Power
                      │ Buck-Boost│
                      └─────┬─────┘
                            │
               ┌────────────┴────────────┐
               │  ESP32-S3-PICO-1-N8R8   │
               │  (8MB Flash, 8MB PSRAM) │
               │  (Crystal + RF built-in)│
               ├──── SPI ──→ ST7789 LCD (240×240)
               ├──── I2S ──→ MAX98357A ──→ Speaker
               ├──── I2C ──→ BME690 (Environment)
               ├──── I2C ──→ BMI270 (6-axis IMU)
               ├──── SPI ──→ MicroSD Card
               ├──── GPIO ──→ Rotary Encoder
               ├──── GPIO ──→ Buttons (Boot, OpsKey)
               ├──── GPIO ──→ WS2812B + 3× PWM LEDs
               ├──── ADC ──→ Battery Voltage Divider
               ├──── USB ──→ USB-C (data + programming)
               └──── RF ──→ IPEX Antenna (WiFi + BLE)
```

## Bus Architecture

Four independent buses — no contention, no mutex required:

| Bus | Pins | Devices | Speed |
|-----|------|---------|-------|
| SPI (LCD) | GPIO6 (SCLK), GPIO7 (MOSI), GPIO14 (DC), GPIO21 (RST) | ST7789 | 40MHz |
| I2S (Audio) | GPIO9 (BCLK), GPIO10 (LRCLK), GPIO11 (DIN) | MAX98357A | 44.1kHz sample rate |
| I2C (Sensors) | GPIO3 (SDA), GPIO4 (SCL) | BME690 (0x76), BMI270 (0x68) | 400kHz |
| SPI (Storage) | GPIO35-38 (MOSI/CLK/CS/MISO) | MicroSD | 20MHz |

## Power Architecture

```
USB 5V ──→ BQ24072 IN
               │
               ├──→ BAT+ (charge 4.2V CC-CV)
               │      │
               │    Li-Ion Battery
               │      │
               └──→ PM_VOut (auto-selects USB or battery)
                       │
                  TPS63001 (buck-boost)
                       │
                   +3.3V Rail ──→ ESP32, sensors, LCD, SD card
                   
MAX98357A VDD ──→ Direct from PM_VOut or +5V (higher volume)
```

### Power Consumption Estimates

| State | Current | Battery Life (1000mAh) |
|-------|---------|----------------------|
| Active (BT audio + LCD) | ~150mA | ~6.5 hours |
| Idle (LCD on, no audio) | ~50mA | ~20 hours |
| Deep Sleep | ~1.1mA | ~38 days |
| Deep Sleep (optimized) | ~0.1mA | ~400 days |

## PCB Stackup

| Layer | Function | Notes |
|-------|----------|-------|
| F.Cu (Top) | Signal + large components | ESP32, USB-C, connectors |
| In1.Cu | GND plane | Continuous, no splits |
| In2.Cu | 3.3V power plane | Continuous |
| B.Cu (Bottom) | Signal + small components | Decoupling caps, resistors, LEDs |

4-layer design provides:
- Solid ground plane for RF performance
- Dedicated power plane reduces noise
- Short return paths for high-speed signals
- Better EMI performance
