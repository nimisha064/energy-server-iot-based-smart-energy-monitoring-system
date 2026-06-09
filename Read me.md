IoT-Based Energy Monitoring System using ESP32

Project Overview

This project is an IoT-Based Energy Monitoring System designed to monitor the current, voltage, and power consumption of electrical loads in real time. The system uses an ESP32 microcontroller and an SCT013-030 Current Transformer (CT) sensor to measure AC current safely without direct electrical contact.

The measured data is processed by the ESP32 and transmitted through Wi-Fi to a web-based dashboard, allowing users to monitor energy consumption from any device connected to the network. To improve reliability and reduce wiring complexity, a custom PCB was designed integrating all required components into a compact and efficient hardware solution.


 Features

 Real-time Current Monitoring
 Power Consumption Calculation
 Voltage-based Energy Estimation
 IoT Dashboard accessible over Wi-Fi
 Mobile and PC Compatible Web Interface
 ESP32-based Embedded System
 Low-cost and Compact PCB Design
 Continuous Energy Usage Monitoring
 Easy Integration for Home and Industrial Loads

 Hardware Components

ESP32 Development Board
SCT013-030 (100A/50mA) Current Transformer Sensor
22 Ω Burden Resistor
10 kΩ Resistors (Voltage Divider)
10 μF Capacitor
Custom Designed PCB
AC Load
USB Power Supply

Software Used

Arduino IDE
ESP32 Board Package
Embedded C/C++
HTML, CSS (Web Dashboard)
Wi-Fi Communication Protocol

 Working Principle

The SCT013-030 CT sensor senses the AC current flowing through the load.
The burden resistor converts the sensor output into a measurable voltage.
A voltage divider and capacitor bias the signal for ESP32 ADC input.
The ESP32 samples the analog signal and calculates:
Current (A)
Voltage (V)
Power (W)
The processed data is hosted on an ESP32 web server and can be viewed through any browser connected to the same Wi-Fi network.
The custom PCB ensures stable operation and compact deployment.

Project Output

The web interface displays:

Current (A)
Voltage (V)
Power (W)
Timestamp of measurement

 Applications
Smart Home Energy Monitoring
Industrial Load Monitoring
Power Consumption Analysis
IoT Automation Projects
Energy Management Systems
Electrical Laboratory Experiments


Hardware
Custom PCB designed for compact implementation
ESP32 Wi-Fi module
SCT013 Current Sensor Interface
Web-based Energy Monitoring Dashboard