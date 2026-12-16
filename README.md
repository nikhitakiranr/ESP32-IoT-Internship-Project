# Integrated ESP32 IoT Monitoring System

## Project Overview
This project is an integrated IoT-based monitoring system developed using the ESP32 microcontroller and FreeRTOS. It combines sensor monitoring, MQTT communication, simulated medical and facility monitoring, automated control, and network fault handling in one system.

The complete project is implemented and tested using the Wokwi simulator.

## Tasks Implemented

### Task 1 – Multi-Sensor Monitoring Using FreeRTOS
- Concurrent sensor monitoring tasks.
- Queue and mutex-based data handling.
- Watchdog monitoring.

### Task 2 – Dual-Role IoT Monitoring Dashboards
- Medical monitoring dashboard.
- Facility management dashboard.
- MQTT-based data communication and aggregation.

### Task 3 – Simulated Dosage Monitoring
- Simulated dosage selection.
- Normal, warning and critical status indication.

### Task 4 – Smart Hospital Bed Positioning
- Servo-based simulated bed positioning.
- Manual and automatic positioning modes.

### Task 5 – Dynamic Sensor Sampling
- Adjustable sensor sampling interval.
- Faster sampling during abnormal conditions.

### Task 6 – Network Failure Detection and Offline Buffering
- Wi-Fi and MQTT failure simulation.
- Offline message buffering.
- Automatic reconnection and message synchronisation.

## Technologies Used
- ESP32
- FreeRTOS
- C/C++
- MQTT
- Wokwi Simulator
- OLED Display
- DHT22 Sensor
- Servo Motor
- LEDs and Pushbuttons

## Project Links
- Wokwi Simulation: https://wokwi.com/projects/482856261803542529

## Repository Contents
- `sketch.ino` – Integrated ESP32 source code.
- `diagram.json` – Wokwi circuit configuration.

## Note
This project is an educational simulation. Medical-related values and dosage functions are simulated and are not intended for real medical use.
