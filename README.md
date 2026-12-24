AUTOCAN: Smart EV Health Monitoring and Battery Management System
AUTOCAN is an embedded-system project concept for monitoring important electric-vehicle (EV) health parameters. It uses three ECUs based on the NXP LPC2129 (ARM7) microcontroller and communicates between ECUs using a Controller Area Network (CAN) bus.

The system monitors temperature, battery voltage, and battery current. The collected information can be shown on an LCD, while a buzzer can provide an alert when configured limits are exceeded. ECU 1 also interfaces with a DC motor through a suitable motor-driver circuit.

Project status: Hardware integration, CAN message definitions, sensor calibration, and warning thresholds should be verified on the actual prototype before the system is used.

Block Diagram
![AUTOCAN system block diagram]image

System Architecture
ECU	Main components	Purpose
ECU 1 — Motor & Temperature	LPC2129, LM35 temperature sensor, DC motor, motor driver	Reads temperature and interfaces with the DC motor through a motor driver.
ECU 2 — Battery Sensing	LPC2129, voltage sensor, current sensor	Measures battery voltage and current using suitable sensor/interface circuits.
ECU 3 — Display & Alert	LPC2129, LCD, buzzer	Displays received status/measurements and provides audible alerts according to programmed conditions.
The three ECUs are intended to exchange data over the CAN bus. Each LPC2129 requires an appropriate CAN transceiver and correct bus wiring/termination for physical CAN communication.

Features
Temperature monitoring using an LM35 sensor.
Battery voltage monitoring.
Battery current monitoring.
Inter-ECU communication over CAN.
LCD status/measurement display.
Buzzer-based warning output.
DC motor interface through a motor driver.
Hardware Requirements
3 × LPC2129 development boards or equivalent target hardware.
1 × LM35 temperature sensor.
1 × voltage-sensing circuit/module suitable for the battery voltage range.
1 × current-sensing circuit/module suitable for the expected current range.
1 × LCD module compatible with the selected interface.
1 × buzzer and suitable driver circuit if required.
1 × DC motor.
1 × motor-driver circuit/module rated for the motor voltage and current.
CAN transceiver hardware for each ECU's CAN interface.
Suitable regulated power supplies, wiring, and CAN bus termination.
Safety note: Do not connect a DC motor, buzzer, or battery directly to LPC2129 GPIO pins. Use suitable driver/interface circuits. Verify sensor output ranges and power ratings before connecting hardware.

Software Requirements
ARM7/LPC2129-compatible C toolchain and programming/debugging setup.
Startup code and linker configuration appropriate to the selected toolchain.
CAN driver code for the LPC2129 and external CAN transceiver hardware.
Sensor acquisition and calibration code.
LCD and buzzer control code.
A programmer/debugger supported by your development board.
Exact tools and libraries depend on your lab setup and compiler.

Working Principle
ECU 1 reads the LM35 temperature sensor and interfaces with the DC motor through a motor driver.
ECU 2 samples the voltage and current sensor circuits and converts their outputs into engineering units using suitable calibration.
Each sensing ECU prepares data for transmission over the CAN bus using the project's agreed CAN message IDs and data format.
ECU 3 receives relevant CAN messages, updates the LCD, and activates the buzzer when programmed alert conditions are met.
The system should detect communication errors and use defined safe behavior if sensor data is invalid or becomes unavailable.
Suggested Repository Structure
AUTOCAN/
├── README.md
├── docs/
│   └── block-diagram.png
├── ecu1-motor-temperature/
├── ecu2-battery-sensing/
├── ecu3-display-alert/
└── docs/   # Add wiring diagrams, CAN message definitions, and test results here
The ECU folders can be populated with source code, project files, and build instructions as implementation progresses.

CAN Communication Plan
Document the following before integrating all ECUs:

CAN bit rate and clock configuration.
CAN identifiers assigned to temperature, voltage, current, and status messages.
Data scaling, units, byte order, and message update rate.
Timeout behavior for missing messages.
Error handling and alert thresholds.
Do not assume example thresholds are safe for a real battery pack; determine limits from the battery and sensor specifications.

Testing Checklist
 Verify the LM35 reading against a reference thermometer.
 Calibrate the voltage sensor against a suitable multimeter.
 Calibrate the current sensor against an appropriate reference instrument.
 Verify the motor driver and motor supply ratings.
 Test CAN communication between each pair of ECUs.
 Verify LCD updates when valid CAN messages arrive.
 Verify buzzer behavior at configured test thresholds.
 Test sensor faults, missing CAN messages, and power-up/reset behavior.
 Record measured results and known limitations.
Future Improvements
Add battery state-of-charge (SoC) estimation.
Add data logging and fault history.
Add fault codes and CAN communication diagnostics.
Add a more complete battery-management strategy after validating the sensing hardware and safety requirements.
Contributors
Add team members and guide details here.

License
Choose a license before publishing or reusing this project. For example, you may use the MIT License if it matches your project's intended distribution.
