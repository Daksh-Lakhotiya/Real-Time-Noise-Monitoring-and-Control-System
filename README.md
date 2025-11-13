Real-Time Noise Monitoring and Control System

This project implements a real-time environmental noise and sound intensity monitoring system using an Arduino and multiple sound sensors (KY-037, MAX9814, LM393). Sensor readings are visualized on an LCD display and noisy conditions trigger LEDs for user alerts.

Features

Live sound monitoring: Detects, measures, and displays sound levels in decibels (dB) using analog and digital sound sensors.

LCD interface: Shows current noise sensor outputs and calculated dB values.

LED indicators: Visual alerts for normal and excessive noise.

Multi-sensor support: Reads from KY-037, MAX9814, and LM393 modules for greater accuracy.

Serial output: Real-time sensor data and calculations are sent to Serial Monitor for debugging/logging.

Hardware Used

Microcontroller: Arduino UNO

Sensors: KY-037 Sound Sensor (Red), MAX9814 Sound Sensor (Purple), LM393 Sound Sensor (Blue)

LCD: 16x2 character display (connected via LiquidCrystal library)

LEDs: For sound and excessive noise indicators

Misc: Jumper wires, breadboard

Pin Connections

Component - Arduino Pin
LCD RS - 12
LCD Enable - 11
LCD D0 - 5
LCD D1 - 4
LCD D2 - 3
LCD D3 - 2
LM393 Sound (Blue) - 6
KY-037 Analog (Red) - A0
MAX9814 Analog (Purple) - A2
KY-037 Digital (Red) - 7
Sound LED - 10
Noise LED - 8

How It Works

All sensors are sampled every loop iteration.

The LCD displays both the analog sensor values and their converted dB values.

When the sensors register sound/noise above a threshold, the LEDs light up for alerts.

Sensor values and dB calculations are printed to Serial for analysis.

Notes

The dB conversion uses factors and constants as per sensor calibration; adjust for your environment/sensors as needed.

All sensor readings and logic assumptions are adjustable (thresholds, pins, etc.).

Make sure all components are properly powered and grounded for safe operation.
