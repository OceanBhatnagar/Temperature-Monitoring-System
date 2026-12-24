<div align="center">

# Temperature & Humidity Monitoring System

**Arduino Uno environmental monitor with DHT11 sensing, 16x2 I2C LCD telemetry, and Serial output**

![Arduino Uno](https://img.shields.io/badge/Arduino_Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Sensor](https://img.shields.io/badge/Sensor-DHT11-2E8B57?style=for-the-badge)
![Display](https://img.shields.io/badge/Display-16x2_I2C_LCD_(0x27)-4B0082?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

[Overview](#overview) · [Hardware Gallery](#hardware-gallery) · [Architecture & Flow](#architecture--flow) · [Hardware & Pinout](#hardware--pinout) · [Repository Structure](#repository-structure) · [Setup & Usage](#setup--usage)

</div>

---

## Overview

This project implements a standalone ambient temperature and relative humidity monitor built on an **Arduino Uno**. The firmware in [`Code/TemperatureInterfacing.ino`](Code/TemperatureInterfacing.ino) samples a **DHT11** digital sensor on pin `D2`, streams readings over USB Serial at `9600` baud, and cycles a **16x2 I2C LCD** (address `0x27`) through a progress animation, numeric readout, and threshold-based weather classification.

### At-a-Glance Specifications

| Parameter | Specification | Source |
| :--- | :--- | :--- |
| **Microcontroller** | Arduino Uno (`U1`) | `Diagram and Schematics/Schematics.pdf` |
| **Sensor** | DHT11 (`DHTTYPE DHT11`) | `Code/TemperatureInterfacing.ino` |
| **Sensor Data Pin** | Digital Pin `2` (`DHTPIN = 2`) | `Code/TemperatureInterfacing.ino` |
| **Display** | 16x2 Character LCD via I2C (`0x27`) | `Code/TemperatureInterfacing.ino` |
| **I2C Bus Pins** | `A4` (`SDA`), `A5` (`SCL`) via `Wire.h` | `Diagram and Schematics/Schematics.pdf` |
| **Serial Baud Rate** | `9600` bps | `Code/TemperatureInterfacing.ino` |
| **Loop Cycle Duration** | ~20.3 s (`12.0 s` animation + `0.3 s` + `5.0 s` + `3.0 s`) | `Code/TemperatureInterfacing.ino` |
| **Weather Threshold** | `t > 20` °C → `Hot Weather`, otherwise `Cold Weather` | `Code/TemperatureInterfacing.ino` |

---

## Hardware Gallery

| Sensing Phase (`Sensing......`) | Live Telemetry (`Temperature:21C` / `Humidity::34%`) |
| :---: | :---: |
| ![Sensing Animation on Hardware](Project%20Photograph/1.jpg) | ![Temperature and Humidity Output on Hardware](Project%20Photograph/2.jpg) |

### Breadboard Simulation Diagram

![TinkerCAD Breadboard Wiring](Diagram%20and%20Schematics/TinkerCAD%20Diagram.png)

> **Schematic Note:** Because TinkerCAD does not include a native DHT11 part, [`Diagram and Schematics/TinkerCAD Diagram.png`](Diagram%20and%20Schematics/TinkerCAD%20Diagram.png) and [`Diagram and Schematics/Schematics.pdf`](Diagram%20and%20Schematics/Schematics.pdf) use a 3-pin `TMP` (`U2`) wired to `U1_3.3V`, `D2`, and `U1_GND` as a stand-in for the 3-pin DHT11 breakout module used on the physical breadboard.

---

## Architecture & Flow

### System Block Diagram

<p align="center">
  <img src="docs/images/architecture_roadmap.png" alt="System Architecture & Engineering Stack" width="100%" />
</p>


### Firmware Execution Loop


- setup(): lcd.init(), lcd.backlight(), Serial.begin(9600), dht.begin() → Read h = dht.readHumidity() & t = dht.readTemperature()
- Read h = dht.readHumidity() & t = dht.readTemperature() → Print 'Humidity:<h>%,Temp:<t> Celsius' to Serial
- Print 'Humidity:<h>%,Temp:<t> Celsius' to Serial → LCD Row 0: 'Sensing......' + Row 1 moving '*' (16 steps x 750 ms + 300 ms)
- LCD Row 0: 'Sensing......' + Row 1 moving '*' (16 steps x 750 ms + 300 ms) → LCD Display: 'Temperature:<t>C' / 'Humidity::<h>%' (5000 ms)
- LCD Display: 'Temperature:<t>C' / 'Humidity::<h>%' (5000 ms) → t > 20 ?
- t > 20 ? -- "Yes" → LCD 'Observation:' / 'Hot Weather' (3000 ms)
- t > 20 ? -- "No" → LCD 'Observation:' / 'Cold Weather' (3000 ms)
- LCD 'Observation:' / 'Hot Weather' (3000 ms) → Read h = dht.readHumidity() & t = dht.readTemperature()
- LCD 'Observation:' / 'Cold Weather' (3000 ms) → Read h = dht.readHumidity() & t = dht.readTemperature()



---

## Hardware & Pinout

### Pin Mapping

| Arduino Uno Pin (`U1`) | Connected Device | Device Pin | Function |
| :--- | :--- | :--- | :--- |
| `D2` | DHT11 Module (`U2` in schematic) | `DATA` (`VOUT` in TinkerCAD) | Single-wire digital sensor data (`DHTPIN = 2`) |
| `A4` | 16x2 I2C LCD (`U3`) | `SDA` | I2C serial data line |
| `A5` | 16x2 I2C LCD (`U3`) | `SCL` | I2C serial clock line |
| `5V` (`U1_5V`) | 16x2 I2C LCD (`U3`) | `VCC` | 5 V power supply for LCD & backlight |
| `3.3V` (`U1_3.3V`) | Schematic Sensor (`U2`) | `+VS` | Sensor supply rail in TinkerCAD schematic |
| `GND` (`U1_GND`) | Sensor & 16x2 I2C LCD (`U3`) | `GND` | Common ground reference |

### Bill of Materials & Libraries

| Category | Item | Details |
| :--- | :--- | :--- |
| **Controller** | Arduino Uno | ATmega328P development board (`U1`) |
| **Sensor** | DHT11 Temperature & Humidity Sensor | 3-pin breakout module on breadboard |
| **Display** | 16x2 Character LCD with I2C Backpack | Configured at I2C address `0x27` (`U3`) |
| **Prototyping** | Solderless Breadboard & Jumper Wires | Used for sensor breakout and bus routing |
| **Firmware Libraries** | `LiquidCrystal_I2C.h`, `DHT.h`, `DHT_U.h`, `Wire.h` | Included in [`Code/TemperatureInterfacing.ino`](Code/TemperatureInterfacing.ino) |

---

## Repository Structure

```text
Temperature-Monitoring-System/
├── Code/
│   └── TemperatureInterfacing.ino        # Main Arduino sketch (DHT11 + I2C LCD + Serial)
├── Diagram and Schematics/
│   ├── Schematics.pdf                    # TinkerCAD circuit schematic (Sheet 1/1)
│   └── TinkerCAD Diagram.png             # Breadboard wiring diagram
├── Project Photograph/
│   ├── 1.jpg                             # Hardware setup showing "Sensing......" screen
│   └── 2.jpg                             # Hardware setup showing "Temperature:21C / Humidity::34%"
├── .gitignore                            # Build, IDE, and OS ignore rules
├── LICENSE                               # MIT License
└── README.md                             # Project documentation
```

---

## Setup & Usage

1. **Install Arduino IDE** and connect the **Arduino Uno** via USB.
2. **Install Required Libraries** via **Sketch → Include Library → Manage Libraries…**:
   - **LiquidCrystal I2C** (providing `<LiquidCrystal_I2C.h>`)
   - **DHT sensor library** by Adafruit (providing `<DHT.h>` and `<DHT_U.h>`)
   - **Adafruit Unified Sensor** (dependency required by `DHT_U.h`)
   - `<Wire.h>` is bundled with the Arduino AVR core.
3. **Wire the Circuit** according to the [Pin Mapping](#pin-mapping) table and [`Diagram and Schematics/Schematics.pdf`](Diagram%20and%20Schematics/Schematics.pdf).
4. **Open & Upload the Sketch**:
   - Open [`Code/TemperatureInterfacing.ino`](Code/TemperatureInterfacing.ino) in Arduino IDE.
   - Select **Tools → Board → Arduino Uno** and choose the active **Port**.
   - Click **Upload**.
5. **Monitor Output**:
   - Observe the 16x2 I2C LCD cycle through `"Sensing......"`, `"Temperature:<t>C"` / `"Humidity::<h>%"`, and `"Observation:"` (`"Hot Weather"` / `"Cold Weather"`).
   - Optionally open **Tools → Serial Monitor** at **`9600` baud** to view `Humidity:<h>%,Temp:<t> Celsius`.

> **I2C Address Note:** If your LCD backlight turns on without showing text, verify whether your PCF8574 backpack uses `0x3F` instead of `0x27` and update `LiquidCrystal_I2C lcd(0x27,16,2);` if needed.

---

## Engineering Highlights & Planned Enhancements

### Highlights
- **Low-Pin-Count Architecture:** Consolidates the 16x2 parallel LCD interface onto two I2C lines (`A4`/`A5`) via `Wire.h`, keeping the remaining digital and analog pins free.
- **Dual Output Telemetry:** Simultaneously drives local LCD UI stages and `9600`-baud Serial logging for debugging or host capture.
- **Visual Progress Feedback:** Uses a 16-column moving `*` cursor animation across row 1 during the sensing phase before presenting readings and weather status.

### Planned Enhancements
- Replace blocking `delay()` calls (`750 ms`, `5000 ms`, `3000 ms`) with non-blocking `millis()` state scheduling.
- Add `isnan()` validation on `dht.readHumidity()` and `dht.readTemperature()` to handle failed sensor reads gracefully.
- Switch `int h, t` to `float` (or formatted decimals) and clean up the `"Humidity::"` double-colon display string.
- Make the `20` °C weather classification threshold configurable via a potentiometer or Serial command.

---

<div align="center">

Built by **Ocean Bhatnagar** · Released under the [MIT License](LICENSE)

</div>
