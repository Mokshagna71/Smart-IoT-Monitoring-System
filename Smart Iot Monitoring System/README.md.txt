# Smart Monitoring System

## Problem Statement
Design an IoT-based monitoring solution for agriculture or aquaculture that monitors soil or water parameters and triggers alerts.

## Scenario
The system monitors soil moisture and temperature for agriculture and triggers irrigation alerts based on threshold values.

## Minimum Expectations
- Sensor selection
- Data flow from sensor to cloud
- Alert logic

## Sensors Used
- Soil Moisture Sensor
- DHT11 Temperature Sensor
- ESP32 Microcontroller
- Relay Module

## Data Flow
Sensor → ESP32 → WiFi → Cloud → Dashboard

## Alert Logic
- Soil moisture below threshold → Irrigation alert ON
- Normal soil moisture → Irrigation OFF

## Outcome
The system ensures efficient water usage and reduces manual monitoring through automated alerts.
