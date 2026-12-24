# AutoCAN: Smart EV Health Monitoring and Battery Management System

## Overview

AutoCAN is an embedded system project designed to monitor the health of an electric vehicle (EV) battery. The system monitors key battery parameters such as **voltage, current, and temperature** to help identify abnormal operating conditions.

The main goal is to protect the battery, support safer operation, and help improve battery service life by detecting conditions that may affect battery performance.

## Objectives

- Monitor EV battery voltage.
- Measure battery current during operation.
- Monitor battery temperature.
- Identify abnormal battery conditions.
- Provide battery-status information to the user or monitoring unit.
- Support timely action when monitored values move outside the configured safe limits.

## Key Features

- Real-time monitoring of battery voltage, current, and temperature.
- Detection of abnormal operating conditions using configured threshold values.
- Battery-health monitoring support.
- Embedded-system-based monitoring and control.

## System Parameters

| Parameter | Purpose |
|---|---|
| Voltage | Monitors the battery voltage level. |
| Current | Monitors the current drawn from or supplied to the battery. |
| Temperature | Monitors battery temperature to identify overheating or abnormal thermal conditions. |

##block diagram
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/d1f04370-9bf9-420f-8501-1559284882ae" />


## Working Principle

1. The system receives measurements of battery voltage, current, and temperature from the corresponding sensing circuits.
2. The controller reads and processes the measured values.
3. The measured values are compared with configured operating limits.
4. If a parameter crosses its configured limit, the system identifies an abnormal condition.
5. The system can then provide a warning or initiate the protective response implemented in the hardware and firmware.

> **Implementation note:** The exact sensors, controller, communication interface, threshold values, warning method, and battery-disconnection mechanism should be documented according to the components and firmware used in the final prototype. Do not treat monitoring software alone as a certified EV battery protection system.

## Hardware Requirements

Add the exact parts used in your prototype:

- Microcontroller / embedded controller: ` [Add controller model] `
- Battery voltage sensing circuit: ` [Add sensor/module] `
- Current sensor: ` [Add sensor/module] `
- Temperature sensor: ` [Add sensor/module] `
- Battery pack / DC supply
- Protection or switching circuit: ` [Add if implemented] `
- Display or communication module: ` [Add if implemented] `
- Connecting wires and supporting components

## Software and Tools

Add the tools used in your implementation:

- Programming language: ` [Add language] `
- IDE / compiler: ` [Add IDE] `
- Simulation or design tool: ` [Add tool, if used] `
- Communication / monitoring application: ` [Add application, if used] `

## Applications

- Electric vehicle battery monitoring prototypes
- Battery-condition monitoring and demonstration systems
- Embedded battery-management learning projects
- Monitoring of voltage, current, and temperature in battery-powered systems

## Future Enhancements

- Add State of Charge (SoC) estimation.
- Add State of Health (SoH) estimation.
- Store battery data for performance analysis.
- Add wireless monitoring and mobile notifications.
- Improve fault detection and protective control.
- Extend the system to monitor individual cells in a battery pack.

## Safety Note

This project is an educational prototype. A practical EV battery-management system requires validated sensing, appropriate electrical isolation, cell-level protection where applicable, thermal management, fault handling, and safety testing. Use suitable protection hardware and qualified engineering review for any real battery pack.

## Project Team

- ` [Add team member names] `

## License

Add a license if you intend to publish or share this project publicly.

