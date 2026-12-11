
#  Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System

##  Project Overview

This project implements a Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System using LPC2129 microcontrollers.

The system monitors engine temperature, controls vehicle indicators, and detects obstacles during reverse operation using an ultrasonic sensor.

It uses CAN (Controller Area Network) communication for reliable real-time data exchange between multiple vehicle nodes.

##  Project Objhttps://github.com/sakshi34jadhav/Multi-Node-CAN-Based-Vehicle-Monitoring-and-Reverse-Safety-System-/edit/main/README.mdectives

-  Monitor engine temperature using DS18B20.
-  Control left and right vehicle indicators.
-  Establish communication between multiple nodes using CAN protocol.
-  Detect obstacles using the HC-SR05 ultrasonic sensor.
-  Provide audible and visual safety alerts.
-  Support forward and reverse operating modes.

## ⚙️ System Architecture

The project consists of three independent nodes:

### 1️ Main Node
- Reads engine temperature using DS18B20.
- Displays temperature on LCD.
- Handles left and right indicator switches using external interrupts.
- Controls forward and reverse modes.
- Communicates with other nodes through CAN.
- Activates buzzer/LED alerts when obstacles are detected.

### 2️ Indicator Node
- Receives commands from the Main Node through CAN.
- Controls left and right indicator LEDs.
- Generates LED sequences according to received commands.

### 3️ Reverse Alert Node
- Measures obstacle distance using HC-SR05.
- Monitors the surrounding area during reverse operation.
- Sends obstacle detection information to the Main Node through CAN.
- Helps provide reverse parking safety alerts.

##  Key Features

-  Multi-node vehicle monitoring.
-  CAN-based communication.
-  Real-time engine temperature monitoring.
-  LCD-based data display.
-  Automatic indicator control.
-  External interrupt handling.
-  Ultrasonic obstacle detection.
-  Buzzer alert system.
-  LED warning indication.
-  Forward and reverse mode selection.

##  Hardware Requirements

| Component | Description |
|---|---|
|  LPC2129 | Microcontroller |
|  MCP2551 | CAN Transceiver |
|  LEDs | Indicator and warning signals |
|  LCD | Display unit |
|  HC-SR05 | Ultrasonic sensor |
|  Switches | Input controls |
|  DS18B20 | Temperature sensor |
|  USB-to-UART | Serial communication |

##  Software Requirements

- Embedded C Programming
- Keil µVision Compiler
- Flash Magic
- LPC2129 Device Support

##  Working Principle

##  Main Node
The Main Node continuously reads engine temperature using the DS18B20 sensor and displays it on the LCD.

External switches control left and right indicators through interrupts.

A mode switch changes the vehicle operating mode between forward and reverse.

During reverse mode, the Main Node receives obstacle information from the Reverse Alert Node through CAN and activates a buzzer or LED warning when required.

### 🚦 Indicator Node
The Indicator Node continuously waits for CAN messages from the Main Node.

Based on the received command, it controls the corresponding left or right indicator LEDs.

### 📏 Reverse Alert Node
The Reverse Alert Node continuously monitors the HC-SR05 ultrasonic sensor.

It measures the distance between the vehicle and nearby obstacles.

If the measured distance is below the configured threshold, it sends an obstacle alert to the Main Node through CAN communication. Otherwise, it sends a normal status signal.

## 📡 CAN Communication

CAN communication is used to exchange information between the three nodes.

- Main Node → Indicator Node: Indicator control.
- Main Node → Reverse Alert Node: Vehicle operating mode.
- Reverse Alert Node → Main Node: Obstacle detection information.
# Block diagram
<img width="1217" height="807" alt="image" src="https://github.com/user-attachments/assets/6242f9bf-b223-4f43-be8c-57c2b8c80aa6" />

## 🛠️ Build and Programming

1.  Download or clone this repository.
2.  Extract the project files.
3.  Open Keil µVision.
4.  Create separate projects for all three nodes.
5.  Add the required C and header files.
6.  Select the LPC2129 microcontroller.
7.  Compile each node separately.
8.  Connect the LPC2129 board using USB-to-UART.
9.  Program the microcontroller using Flash Magic.
10. Connect all nodes through the CAN bus.
11. Test the complete system.

## 🧪 Testing Procedure

- ✅ Test LCD display functionality.
- ✅ Test DS18B20 temperature measurement.
- ✅ Test external interrupt switches.
- ✅ Test ultrasonic distance measurement.
- ✅ Test CAN communication between nodes.
- ✅ Test left and right indicator operations.
- ✅ Test forward and reverse mode switching.
- ✅ Test obstacle detection and buzzer alerts.

##  Applications

-  Automotive embedded systems.
-  Reverse parking assistance.
-  CAN-based vehicle networks.
-  Vehicle indicator control systems.
-  Vehicle safety and monitoring systems.
-  Embedded system development.

##  Future Enhancements

-  GPS-based vehicle tracking.
-  Wireless vehicle monitoring.
-  Real-time vehicle data logging.
-  Advanced driver assistance features.
-  Integration of additional automotive sensors.

## 🎓 Learning Outcomes
- Embedded C Programming.
- LPC2129 Microcontroller Architecture.
- CAN Protocol and Communication.
- GPIO and ADC Interfacing.
- External Interrupts.
- Sensor Interfacing.
- Multi-node Embedded System Design.

##  Conclusion

The Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System demonstrates the application of embedded systems and CAN communication in automotive safety.

It integrates engine temperature monitoring, vehicle indicator control, and reverse obstacle detection using three independent LPC2129 microcontroller nodes.

This project provides practical experience in automotive embedded systems, sensor interfacing, and real-time communication.

# 🔧 Embedded C | LPC2129 | CAN Protocol | Automotive Safety
