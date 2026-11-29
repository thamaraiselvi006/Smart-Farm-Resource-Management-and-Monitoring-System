
# Smart Farm Resource Management and Monitoring System

## Overview
An ESP32-based smart farming system designed to monitor borewell water levels, detect wildlife movement, observe crops and provide alerts to farmers.

## Features
- Borewell water-level monitoring using a water-level sensor.
- Wildlife intrusion detection using a PIR sensor.
- GSM-based SMS alerts.
- Crop observation using ESP32-CAM.
- Wi-Fi-based remote monitoring using ThingSpeak.

## Block Diagram

```mermaid
flowchart TD
    A["Water-Level Sensor<br/>(Borewell)"] --> C["ESP32<br/>(Main Controller)"]
    B["PIR Sensor<br/>(Wildlife Detection)"] --> C
    C --> D["GSM Module<br/>(SMS Alert)"]
    C --> E["ESP32-CAM<br/>(Crop Observation)"]
    C --> F["Wi-Fi / ThingSpeak<br/>(Remote Monitoring)"]
    D --> G["SMS to Farmer"]
    E --> H["Crop Image"]
```

## Hardware Components
- ESP32 Development Board
- Water-Level Sensor
- PIR Motion Sensor
- GSM Module
- ESP32-CAM
- Power Supply

## Software and Tools
- C (ESP-IDF)
- ThingSpeak
- ESP32
- Wi-Fi

## Working
1. The water-level sensor monitors the borewell water level.
2. The PIR sensor detects wildlife movement.
3. ESP32 processes the sensor data.
4. GSM sends an SMS alert when wildlife is detected.
5. ESP32 sends water-level and motion data to ThingSpeak through Wi-Fi.
6. ESP32-CAM is used for crop observation.

## GPIO Connections
| Component | ESP32 GPIO |
|---|---|
| Water-Level Sensor | GPIO34 (ADC) |
| PIR Sensor | GPIO27 |
| GSM TX | GPIO17 |
| GSM RX | GPIO16 |

> GPIO assignments are example connections and must be verified against the actual hardware wiring. ESP32-CAM is a separate module and its connections are not specified here.

## Author
Electronics and Communication Engineering Student
