# Industry Project Roadmap

This repository is the portfolio and implementation space for end-to-end embedded engineering projects. Each project should connect a real engineering problem to requirements, hardware/software architecture, firmware, data, tests, measurements and documented limitations.

## Recommended project sequence

| ID | Project | Main engineering themes | Suggested target |
|---|---|---|---|
| 01 | Industrial Motor Condition Monitoring | Sensors, ADC, signal processing, MQTT, anomaly detection | ESP32; optional external sensor module |
| 02 | Smart Energy and Power Monitoring | Voltage/current sensing concepts, energy calculations, Modbus/MQTT, dashboard | ESP32 or STM32 with safe isolated measurement hardware |
| 03 | Diesel Generator Monitoring Gateway | Electrical telemetry, alarms, data logging, IoT dashboard | ESP32 gateway / simulated data first |
| 04 | Industrial Environmental Monitoring Node | Temperature, humidity, pressure, calibration records, low-power design | ESP32 / STM32 |
| 05 | Predictive Maintenance Edge-AI Demonstrator | Feature extraction, baseline models, TinyML deployment and validation | Host first, then supported MCU |
| 06 | Industrial Protocol Gateway | UART, RS-485, Modbus RTU, MQTT, error handling | MCU plus isolated RS-485 transceiver |

## Required engineering workflow

1. Problem statement and intended use.
2. Requirements with measurable acceptance criteria.
3. System context and block diagram.
4. Component selection with datasheet references.
5. Electrical interface and safety review.
6. Firmware architecture and state machine.
7. Data schema and communication protocol.
8. Unit, integration and system test plans.
9. Build, flash and test evidence.
10. Results, limitations, lessons learned and future improvements.

## Evidence standard

Distinguish clearly between:
- Simulated results.
- Synthetic dataset results.
- Host-side software tests.
- Bench measurements on identified hardware.
- Field measurements under documented conditions.

Never claim hardware testing, calibration, compliance, accuracy, predictive performance or safety validation unless it was actually performed and evidence is recorded.

## Portfolio quality

A project is ready to showcase when another engineer can understand the problem, reproduce the software build, identify the hardware, follow the test procedure, inspect results and understand the limitations.
