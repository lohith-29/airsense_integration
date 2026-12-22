# AirSense: IoT Indoor Air Quality Monitor

Electronics and Hardware Systems Integration internship project: a five-week set of planning and design documents for a hypothetical indoor air quality monitor.

> This is a documentation project. No hardware has been built, there is no firmware code, and all performance data in Week 5 is simulated.

## Overview

AirSense is designed to measure CO₂, particulate matter, VOCs, temperature, humidity and pressure, show readings on an OLED display and publish them over Wi-Fi.

## Reports

| Week | Topic | File |
|------|-------|------|
| 1 | System integration strategy and project plan | `AirSense_Integration_Plan.docx` |
| 2 | Hardware component layout and interface specification | `AirSense_Layout_Interface_Spec.docx` |
| 3 | Implementation roadmap and risk mitigation | `Week3_AirSense_Implementation_Roadmap.docx` |
| 4 | Testing, verification and QA plan | `Week4_AirSense_Test_QA_Plan.docx` |
| 5 | Performance evaluation and continuous improvement | `Week5_AirSense_Performance_Improvement_Report.docx` |

## Proposed Hardware

| Function | Component |
|----------|-----------|
| Controller, Wi-Fi, BLE | ESP32-S3-WROOM-1 |
| CO₂ | Sensirion SCD41 |
| Particulate matter | Sensirion SPS30 |
| VOC | Sensirion SGP40 |
| Temperature, humidity, pressure | Bosch BME280 |
| Display | SSD1306 OLED |
| Power | USB-C 5 V with AP63203 3.3 V buck |

**Interfaces:** I²C, UART, USB, Wi-Fi (MQTT over TLS), BLE, GPIO

## Project Plan

- **Duration:** 24 weeks (4 January to 18 June 2027)
- **Estimated budget:** about ₹23.5 lakh, including 10% contingency
- **Method:** V-model with staged, bottom-up integration

## Status

Preliminary design. Costs, loads and benchmarks are planning estimates and need to be verified against datasheets, supplier quotes and prototype testing.

## Author

Lohith Pulivarthi
B.Tech ECE, Anurag University, Hyderabad
