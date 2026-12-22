# INTELLISTICK 2.0 – Smart Navigation Cane

## Project Description

INTELLISTICK 2.0 is an assistive navigation device designed to help visually impaired individuals detect nearby obstacles and receive directional audio guidance. It uses an ESP32 microcontroller, an 8×8 Time-of-Flight (ToF) distance sensor, and an audio playback module to provide obstacle detection and directional feedback.

The system also features a browser-based interface that allows users to view detected obstacles through a real-time heatmap and configure selected operating parameters wirelessly.

## Key Features

- **Obstacle Detection:** Uses the VL53L7CX ToF sensor to capture an 8×8 grid of distance measurements.
- **Directional Audio Guidance:** Uses a JQ6500 MP3 module and speaker to provide pre-recorded audio prompts.
- **Real-Time Heatmap:** Displays detected obstacles through a browser-based 8×8 visualization.
- **Wireless Configuration:** Allows adjustment of detection range, scanning frequency, center band width, and sensor offset.
- **Standalone Operation:** Uses a rechargeable battery and an ESP32-hosted Wi-Fi access point.
- **3D-Printed Structure:** Uses a custom enclosure designed to house and protect the electronic components.

## Hardware Components

- ESP32-WROOM-32 development board
- VL53L7CX Time-of-Flight sensor
- JQ6500 MP3 audio module
- Miniature speaker
- 3.7 V Li-ion battery
- PowerBoost 1000 charging and power board
- 3D-printed PLA enclosure, handle, and shaft

## Technology Stack

- **Microcontroller:** ESP32
- **Programming Language:** C++ (Arduino framework)
- **Distance Sensing:** VL53L7CX ToF sensor
- **Communication:** I²C, UART, Wi-Fi
- **Audio Playback:** JQ6500 MP3 module
- **Web Interface:** HTML, CSS, and JavaScript
- **Persistent Configuration:** ESP32 Preferences API / Non-Volatile Storage (NVS)

## Repository Contents

The repository contains the source code and technical documentation for the INTELLISTICK 2.0 system.

- `README.md` – Project overview, features, hardware requirements, and basic setup information.
- `01_Source_Code/` – ESP32 firmware source code.
- `03_Documentation/` – System technical overview and supporting technical documents.

## Installation and Setup

### Requirements

- Arduino IDE
- ESP32 board support package
- Compatible ESP32 development board
- Required sensor and audio module libraries used by the firmware

### Basic Setup

1. Download or clone this repository.
2. Open the ESP32 firmware sketch in Arduino IDE.
3. Install the required libraries used by the source code.
4. Select the appropriate ESP32 board and COM port.
5. Connect the ESP32 to the computer using a USB data cable.
6. Compile and upload the firmware to the ESP32.
7. Power the device and connect to its Wi-Fi access point.
8. Open the device's web interface using the IP address configured in the firmware.

**Note:** Refer to the source code for the exact Wi-Fi credentials, board configuration, and required library versions.

## System Operation

The VL53L7CX sensor captures distance information from the surrounding environment. The ESP32 processes the 8×8 distance data, estimates the horizontal position of detected obstacles, and classifies their direction.

When the obstacle detection and trigger conditions are met, the ESP32 sends the corresponding command to the JQ6500 audio module to play the appropriate directional prompt.

At the same time, the ESP32 provides processed sensor information to a connected browser through its embedded web server.

## Technical Documentation

Refer to the `02_Documentation/` folder for the System Technical Overview, which discusses the system architecture, hardware connections, firmware structure, algorithms, and web application.

## Project Purpose

INTELLISTICK 2.0 demonstrates the integration of embedded systems, distance sensing, audio feedback, and wireless web technologies in developing an assistive navigation solution.

---

**Project:** INTELLISTICK 2.0 – Smart Navigation Cane
**Platform:** ESP32
**Development Framework:** Arduino

