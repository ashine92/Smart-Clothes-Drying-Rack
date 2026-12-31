# Smart Clothes Drying Rack

An IoT system that automatically retracts and extends a clothes drying rack according to the weather, and can also be controlled with push buttons or remotely through Blynk. An **Arduino Uno R3** reads the sensors and drives the motor, while an **ESP32** provides Wi-Fi and exchanges data with the Arduino over UART.

<p align="center">
  <a href="https://drive.google.com/file/d/1l3RLmHmT0AAGDJWViwp1GbzQit6q_Qk5/view">
    <img src="docs/images/video-demo-button.svg" alt="Watch video demo" width="320">
  </a>
</p>

<p align="center">
  <img src="docs/images/mo-hinh-1.jpg" alt="Finished prototype" width="62%">
  <img src="docs/images/mo-hinh-2.jpg" alt="Prototype, side view" width="30%">
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Hardware](#hardware)
- [Wiring](#wiring)
- [Software](#software)
- [Setup](#setup)
- [Limitations and Future Work](#limitations-and-future-work)
- [Team](#team)

## Introduction

Drying clothes outdoors depends heavily on the weather: when nobody is home, a sudden shower is enough to soak the laundry again. Commercial electric drying racks tend to be expensive and lack weather sensors, while traditional racks are fully manual. This project aims to build a low-cost prototype that brings the clothes in when it rains and can be monitored remotely.

## Features

- **Automatic mode:** retracts the rack when the rain sensor detects water (analog value < 500) and extends it when dry.
- **Manual mode:** hold a button to run the motor, release it to stop.
- **Remote control:** a retract/extend switch in Blynk.
- **Monitoring:** temperature, humidity, rain and light readings are sent to Blynk.
- **Limit switches:** mark both ends of the rack's travel.
- **16x2 LCD:** shows the mode selection menu.

Temperature, humidity and light are currently used for monitoring only; the retract/extend decision is based on the rain sensor.

## System Architecture

The diagrams below come from the project report and are labelled in Vietnamese.

### Overview block diagram

<p align="center"><img src="docs/images/so-do-khoi-tong-quat.png" alt="Overview block diagram" width="60%"></p>

### Detailed block diagram

<p align="center"><img src="docs/images/so-do-khoi-chi-tiet.png" alt="Detailed block diagram" width="85%"></p>

| Block | Components | Role |
|---|---|---|
| Sensing | Rain sensor, LDR, DHT11 | Collects environmental data |
| Central processing | Arduino Uno R3 | Makes control decisions |
| Remote connectivity | ESP32 | Relays data and commands between the Arduino and Blynk |
| Actuation | L9110, gear motor, limit switches | Moves the rack |
| Interface | LCD, 3 push buttons, Blynk | Display and control |

## Hardware

| # | Component | Qty | Cost (VND) |
|---|---|---|---|
| 1 | ESP32-WROOM-32 | 1 | 102,000 |
| 2 | Arduino Uno R3 | 1 | 225,000 |
| 3 | Large PCB | 2 | 20,000 |
| 4 | Small PCB | 1 | 5,000 |
| 5 | 30 cm jumper wires | 20 | 40,000 |
| 6 | DHT11 temperature and humidity sensor | 1 | 20,000 |
| 7 | Rain sensor | 1 | 13,000 |
| 8 | Light sensor (LDR) | 1 | 8,000 |
| 9 | Limit switch module | 2 | 23,000 |
| 10 | Gear motor | 1 | 30,000 |
| 11 | 30x60 Fomex board | 4 | 60,000 |
| 12 | Pulley gear | 1 | 22,000 |
| 13 | 50 cm timing belt | 1 | 30,000 |
| 14 | 5V–12V power supply board | 1 | 18,000 |
| | **Total** | | **616,000** |

The build also uses an L9110 motor driver and an I2C LCD, which are not listed in the report's cost table.

## Wiring

<p align="center"><img src="docs/images/so-do-ket-noi.jpg" alt="Wiring diagram" width="100%"></p>

| Arduino Uno | Connected to |
|---|---|
| A0 | Rain sensor (analog) |
| A1 | Light sensor (analog) |
| A4 / A5 | LCD SDA / SCL |
| D3 | Menu button |
| D5 | Button A (select automatic / run `left()`) |
| D4 | Button B (select manual / run `right()`) |
| D6 | DHT11 |
| D8 / D9 | L9110 A-1A / A-1B |
| D11 / D10 | Limit switch 1 / 2 |
| D12 (RX) | ESP32 GPIO17 (TX) |
| D13 (TX) | ESP32 GPIO16 (RX) |
| GND | Common ground for all modules |

> The Arduino Uno uses 5V logic and the ESP32 uses 3.3V, so add a voltage divider or level shifter on the D13 → GPIO16 line.

## Software

### Project structure

```
.
├── Arduino_Controller/main/
│   ├── main.ino                 # setup(), loop(), mode switching
│   ├── control.h / .ino         # Motor control
│   ├── sensor.h / .cpp          # DHT11, rain and light readings
│   ├── remote.h / .cpp          # Commands from the ESP32
│   └── user_interface.h / .cpp  # LCD
├── ESP32_Connectivity/main/
│   ├── main.ino
│   ├── blynk_config.h / .cpp    # Wi-Fi and Blynk
│   ├── uart_com.h / .cpp        # UART with the Arduino
│   └── sensor_parser.h / .cpp   # Parses data and sends it to Blynk
├── docs/images/
└── flowchart.md                 # Detailed Mermaid flowcharts
```

### Communication

UART at 9600 bps. The Arduino sends one line per cycle (about every 2 seconds):

```
TEMP:30.00,HUMI:70.00,RAIN:900,LUX:450
```

| Blynk Virtual Pin | Data |
|---|---|
| V0 | Temperature |
| V1 | Humidity |
| V2 | Rain sensor value |
| V3 | Light sensor value |
| V4 | Control command (`1` → `left()`, `0` → `right()`) |

<p align="center"><img src="docs/images/blynk-dashboard.png" alt="Blynk dashboard" width="85%"></p>

### State diagrams

These two diagrams describe the design in the project report.

| User interaction | Automatic mode |
|---|---|
| <img src="docs/images/fsm-nguoi-dung.png" alt="User interaction state machine" width="380"> | <img src="docs/images/fsm-tu-dong.png" alt="Automatic mode state machine" width="380"> |

### Main program flowchart

<p align="center"><img src="docs/images/luu-do-chuong-trinh-chinh.png" alt="Main program flowchart" width="60%"></p>

See [flowchart.md](flowchart.md) for the flowchart of each function.

## Setup

1. Install the Arduino IDE, the **ESP32** board package and the **DHT sensor library**, **LiquidCrystal I2C** and **Blynk** libraries.
2. Create a Blynk template with virtual pins V0–V4.
3. Set your Template ID and Auth Token in `blynk_config.h`, and your Wi-Fi name and password in `blynk_config.cpp`.
4. Upload `Arduino_Controller/main` to the Arduino Uno and `ESP32_Connectivity/main` to the ESP32.
5. On the menu screen, press **A** for automatic mode or **B** for manual mode; press **Menu** to go back.

## Limitations and Future Work

**Limitations:** low-cost sensors are prone to oxidation and dirt, and dew can trigger false rain readings; the system depends on mains power and Wi-Fi; the prototype frame is not suited to long-term outdoor use.

**Future work:**
- Use weather forecasts and send notifications to the user.
- Integrate with smart home platforms and voice assistants.
- Build a dedicated mobile app.
- Add solar power.
- Use a waterproof (IP65) enclosure and a corrosion-resistant frame.

## Team

**Group 2**, supervised by Phạm Quốc Hợp

- Nguyễn Ngọc Hồng Ánh
- Phan Ngọc Ngân
- Võ Thị Kim Thoa

Contact: nguyenAtm0902@gmail.com
