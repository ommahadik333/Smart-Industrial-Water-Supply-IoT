# Smart Industrial Water Supply & Telemetry System
**Achievement:** Runner-Up — Electronova National Hackathon

## Overview
An end-to-end IoT-based industrial water distribution and monitoring solution designed to automate pump/valve control, detect anomalies, and provide real-time telemetry dashboards.

## System Architecture & Hardware
* **Microcontroller:** ESP32 (Wi-Fi + Dual-Core processing)
* **Sensors & Actuators:** Flow Rate Sensor, Ultrasonic Level Sensor, Solenoid Valve, Relay Module
* **Communication & Cloud:** MQTT Protocol, ThingSpeak / Real-Time Dashboard
* **Protocols:** UART, GPIO, ADC

## Key Features
* **Automated Control Logic:** Threshold-based valve and pump actuation to prevent overflow and dry-run faults.
* **Real-Time Telemetry:** Live flow rate, tank level, and system health alerts pushed over MQTT.
* **Industrial Reliability:** Hardware-level fault isolation and fail-safe manual override.
