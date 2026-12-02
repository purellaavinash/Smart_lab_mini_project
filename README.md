# SMARTLAB GUARDIAN: SECURE AND AUTOMATED LABORATORY CONTROL SYSTEM

##  Project Overview

SmartLab Guardian is an embedded-based laboratory automation and security system developed using the LPC2148 ARM7 microcontroller. The system integrates password-based access control, RTC-based scheduling, IR remote operation, LCD monitoring, and interrupt-based emergency shutdown.

The project aims to improve laboratory security, automate equipment operation, reduce unnecessary energy consumption, and provide a safer laboratory environment.

## Objectives

- Password-based access control using a keypad.
- Automated equipment control using Real-Time Clock (RTC).
- Remote equipment control using an IR TV remote.
- LCD-based system status monitoring.
- Emergency shutdown using external interrupts.
- RTC time editing functionality.
- Improved laboratory safety and energy efficiency.

##  Hardware Components

- LPC2148 ARM7 Microcontroller
- LCD Display
- Keypad
- Real-Time Clock (RTC)
- TSOP1738 IR Receiver
- TV Remote
- LEDs
- Buzzer
- Switches
- Relay Drivers

##  Software & Tools

- Embedded C
- Keil µVision
- Proteus
- Flash Magic

## Working Principle

### 1. Password Authentication
The user enters a password through the keypad. The system verifies the password and allows access to laboratory equipment based on authentication.

### 2. RTC-Based Scheduling
The RTC maintains the current time and enables automatic equipment operation according to predefined laboratory timings.

### 3. IR Remote Control
An IR TV remote is used for supervisory control of laboratory equipment. The TSOP1738 receiver receives IR signals, which are processed by the LPC2148 microcontroller.

### 4. LCD Display
The LCD displays system information, time, authentication status, equipment status, and operational messages.

### 5. Emergency Shutdown
An external interrupt is used for emergency shutdown. When the emergency switch is activated, the system immediately switches off controlled equipment and provides warning indications.

### 6. RTC Editing
A separate external interrupt enables RTC editing mode, allowing administrators to update the time settings.

##  Block Diagram

![SmartLab Guardian System Architecture](https://github.com/purellaavinash/Smart_lab_mini_project/blob/978f40d867519a02967ae65935beac79e9859e93/SmartLab%20Guardian%20System%20Architecture.png?raw=true)

##  Circuit Diagrams

### LPC2148 Circuit

![LPC2148 Circuit](https://github.com/purellaavinash/Smart_lab_mini_project/blob/2890285db8cd3936df49d7d05d5d12a05ef0a9d5/LPC2148.jpeg)

### LCD Interfacing

![LCD Circuit](https://github.com/purellaavinash/Smart_lab_mini_project/blob/2e8e561f4df6cbd2e1e8a0da310e5061bfdb3fb5/LCD%20INTERFACE.png)

### Keypad Interfacing

![Keypad Circuit](images/keypad-circuit.png)

### RTC Interfacing

![RTC Circuit](images/rtc-circuit.png)

### IR Remote Interfacing

![IR Circuit](images/ir-circuit.png)

### Emergency Switch Interfacing

![Emergency Circuit](images/emergency-circuit.png)

##  Project Images

### Hardware Setup

![Hardware Setup](images/hardware-setup.jpg)

### Proteus Simulation

![Proteus Simulation](images/proteus-simulation.png)

### Project Demonstration

![Project Demo](images/project-demo.jpg)


##  Applications

- Educational Laboratories
- Research Laboratories
- Engineering Colleges
- Industrial Training Centers
- Smart Campus Automation

## Advantages

- Secure laboratory access
- Automated equipment scheduling
- Remote control functionality
- Emergency safety mechanism
- Reduced energy consumption
- Efficient laboratory management


##  Project Details

- **Project:** SmartLab Guardian – Secure and Automated Laboratory Control System
- **Microcontroller:** LPC2148 ARM7
- **Programming Language:** Embedded C
- **IDE:** Keil µVision
- **Simulation Tool:** Proteus


