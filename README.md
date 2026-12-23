# Gas Leakage Detection System

## Project Abstract

The Gas Leakage Detection System is a sensor-based solution designed to detect LPG, CNG, smoke, and fumes in residential and industrial environments. The system uses an MQ-5 gas sensor with an Arduino Uno to identify hazardous gas concentrations and initiate automatic preventive and alert actions. When leakage is detected, the system activates a buzzer, controls a valve mechanism through a servo motor, operates ventilation, and sends alerts through a GSM module. The project aims to improve safety, prevent suffocation and explosions, and reduce economic and environmental losses caused by gas leakage.

## Project Overview

This project provides an automatic gas leakage detection and prevention system for domestic and industrial applications. It continuously monitors the surrounding atmosphere for leakage and responds through a combination of detection, alerting, ventilation, and valve-control mechanisms.

The system is intended to detect hazardous gases before they reach dangerous levels and ensure that users are informed promptly. It provides a low-cost, lightweight, portable, and user-friendly approach to improving workplace and household safety.

**Note:** The document refers to both the MQ-5 and MQ-6 sensors. The MQ-5 sensor is used in the component list, proposed methodology, and key component description.

## Problem Statement

Gas leakage can occur from LPG cylinders, pipelines, stoves, and industrial systems due to accidental or intentional causes. Harmful gaseous leaks can contaminate the environment, cause suffocation, trigger explosions, or damage human health and property.

Major industrial incidents have demonstrated the serious consequences of unattended gas leaks. The proposed system addresses the need for an automatic mechanism that can detect leakage, alert users, reduce exposure, and prevent further danger.

## Project Objectives

- Detect LPG, CNG, smoke, fumes, and related hazardous gases.
- Provide an automatic alert upon gas detection.
- Control the gas valve through an appropriate motor mechanism.
- Improve ventilation to reduce suffocation risks.
- Notify users through audible alerts and GSM-based communication.
- Provide an affordable and portable safety solution for domestic and industrial environments.
- Reduce environmental contamination and economic losses caused by gas leakage.

## Hardware and Software Requirements

### Hardware

- Arduino Uno board
- MQ-5 LPG/CNG gas sensor
- Servo motor
- Stepper motor
- Relay
- GSM module
- LED display
- LCD display
- Buzzer
- Breadboard
- Arduino Uno cable
- Jumper wires
- Automated valve knob
- Window-control mechanism
- Exhaust fan connection

### Software

- Arduino IDE

## Technologies and Components Used

- Arduino Uno microcontroller
- MQ-5 gas sensor
- Arduino IDE
- GSM communication module
- Servo motor
- Relay-based control
- Buzzer for audible alerts
- LED and LCD displays
- Breadboard and jumper-wire based hardware integration
- Automated valve knob
- Automated ventilation and window-control mechanism
- Exhaust fan

## Working Principle

The MQ-5 gas sensor continuously monitors the gas concentration in the surrounding environment. When leakage is detected, the Arduino Uno receives the sensor signal and activates the programmed output actions.

The system then:

1. Produces an audible buzzer alert.
2. Sends or initiates alerts to the user through the GSM module.
3. Controls the valve mechanism to stop the gas flow.
4. Operates the ventilation mechanism to allow fresh air into the affected area.
5. Provides visual indication through the LED or LCD display.

The servo motor is responsible for controlling the valve knob, while the window mechanism operates to reduce suffocation and allow outside air to enter.

## Methodology

### Detection System

The MQ-5 gas sensor continuously monitors the gas concentration and identifies leakage, smoke, or fumes.

### Prevention System

The Arduino Uno controls a servo motor attached to the gas valve knob to close the valve when leakage is detected. The system also controls ventilation by operating an exhaust fan and opening the window.

### Alerting System

A buzzer provides an immediate local warning. A GSM module sends an SMS alert to the user and supports a call notification upon detection.

## Key Features

- Continuous gas concentration monitoring
- Automatic gas leakage detection
- Servo motor-based valve control
- Audible and visual alerts
- GSM-based SMS and call notifications
- Automatic ventilation support
- Lightweight, portable, and user-friendly design
- Suitable for domestic and industrial safety applications

## Results and Outcomes

The MQ-5 sensor successfully detected gas leakage and transmitted the signal to the Arduino Uno. The Arduino processed the detection and activated the programmed responses, including:

- Buzzer activation
- Valve control through the servo motor
- Window operation for ventilation
- Gas leakage warning to the user
- Improved prevention of suffocation and hazardous effects

The proposed system demonstrated its ability to distinguish and respond to harmful gas, smoke, and fumes while providing an environment-focused safety solution.

## My Contributions

- Participated in the design and development of the complete gas leakage detection system.
- Performed hardware integration and electrical connections among the Arduino Uno, sensors, motors, buzzer, relay, and display components.
- Implemented the circuit arrangement using Tinkercad for system modeling and visualization.
- Assisted in connecting the detection, prevention, and alerting subsystems.
- Worked collaboratively on the project under the supervision of Prof. Soumitra Keshari.

## Future Scope

The system can be extended for use in smart houses and advanced safety applications through Wi-Fi and software-based control. It may also be adapted for industries and factories to improve worker safety and reduce the risk of major gas-related accidents.
