# Factory Configuration Baseline

**Baseline identifier:** FACTORY_BASELINE_001
**Baseline date:** July 30, 2026
**Project:** STM32 Autonomous Robot
**Robot platform:** ELEGOO Smart Robot Car V4.0

## Purpose

This document records the robot's known physical, electrical, firmware, and functional state before STM32F407 or XIAO ESP32S3 Sense integration begins.

The factory configuration serves as the project's known-good reference. Future modifications and test results will be compared against this baseline so that failures, improvements, and configuration changes can be traced accurately.

## Evidence Classification

Project statements use the following classifications:

- **CONFIRMED:** Supported by physical inspection, measurement, photographs, source files, successful build output, or repeatable test evidence.
- **PROPOSED:** A planned design, assignment, architecture, or feature that has not yet been physically validated.
- **BLOCKED:** Work that cannot proceed safely or correctly because a required measurement, component, document, tool, or decision is missing.
- **UNRESOLVED:** A question whose answer is not yet known and must not be replaced with an assumption.

## Confirmed Physical Configuration

- **CONFIRMED — Robot platform:** The project uses an ELEGOO UNO R3 Smart Robot Car Kit V4.0.
- **CONFIRMED — Current primary controller:** The original Arduino Uno R3 remains installed.
- **CONFIRMED — Interface shield:** The ELEGOO SmartCar Shield V1.1 remains installed.
- **CONFIRMED — Motor driver:** The installed hardware variant uses a TB6612 dual-channel motor driver.
- **CONFIRMED — Inertial sensor:** The installed hardware variant uses an MPU6050 IMU.
- **CONFIRMED — Drivetrain:** Four separate TT geared DC motors are installed, one for each wheel.
- **CONFIRMED — Motor grouping:** The two left-side motors form one electrical drive group, and the two right-side motors form the second electrical drive group.
- **CONFIRMED — Ultrasonic sensor:** An HC-SR04 ultrasonic sensor is installed at the front of the robot.
- **CONFIRMED — Servo assembly:** Two servos form the existing front pan-and-tilt assembly.
- **CONFIRMED — Line sensors:** A three-channel line-tracking sensor board is installed underneath the chassis.
- **CONFIRMED — Camera system:** The original ESP32 camera subsystem remains installed.
- **CONFIRMED — Additional factory peripherals:** The robot includes an RGB LED, mode button, IR receiver, and battery-voltage monitoring circuit.
- **CONFIRMED — Power source:** The existing battery pack remains installed as the robot's present energy source.
- **CONFIRMED — Factory wiring:** The original factory wiring remains connected.
- **CONFIRMED — Mechanical modification status:** No permanent chassis cutting, drilling, or controller-mount modification has been completed.
- **CONFIRMED — STM32 installation status:** The STM32F407 Discovery board has not been mounted or electrically connected to the robot.
- **CONFIRMED — XIAO installation status:** The XIAO ESP32S3 Sense has not been mounted or electrically connected to the robot.
- **CONFIRMED — Custom interface status:** No custom interface harness, level shifter, regulator, or robot-specific PCB has been installed.

## Confirmed Factory Functionality

The following results describe the robot's known behavior before the STM32 migration begins.

| Factory function | Observed result | Classification |
|---|---|---|
| Robot power-on | The robot powers on successfully using the existing battery and factory electronics. | CONFIRMED |
| Factory firmware execution | The firmware already installed on the Arduino Uno runs successfully. | CONFIRMED |
| Wi-Fi connection | A phone has successfully connected to the robot through the existing factory Wi-Fi system. | CONFIRMED |
| Phone-based motion control | The robot has responded successfully to movement commands from the factory phone interface. | CONFIRMED |
| Camera streaming | The existing ESP32 camera subsystem has successfully provided a camera stream. | CONFIRMED |
| General factory operation | Tested factory functions were reported as working except for complete line-following validation. | CONFIRMED |
| Line-following operation | Line-following behavior has not been fully validated because a suitable test track was not available. | UNRESOLVED |

## Factory Firmware Preservation Status

- **CONFIRMED — Installed firmware:** Working factory firmware remains installed on the Arduino Uno.
- **CONFIRMED — Firmware preservation:** The working Arduino firmware has not been overwritten during this sprint.
- **CONFIRMED — Source-code availability:** The original ELEGOO firmware package was previously located.
- **CONFIRMED — Previous compilation problem:** An attempt to compile the factory source encountered a FastLED and Servo timer-related linker conflict after the original missing-library problem was addressed.
- **UNRESOLVED — Clean source recompilation:** Successful recompilation of the factory source has not yet been confirmed.
- **PROPOSED — Preservation rule:** The installed working firmware will remain untouched until a safe recovery method and validated replacement subsystem exist.

## Confirmed Factory Arduino Signal Map

The following mappings describe the existing Arduino Uno factory firmware and SmartCar Shield interface.

These values are historical factory mappings only. They are not approved STM32F407 pin assignments.

| Subsystem | Signal or function | Factory Arduino pin | Signal role |
|---|---|---:|---|
| User interface | Mode button | D2 | Digital input |
| Motor driver | TB6612 standby | D3 | Digital output and driver enable control |
| Lighting | RGB LED data | D4 | Addressable LED data output |
| Right drive group | Motor PWM | D5 | PWM output |
| Left drive group | Motor PWM | D6 | PWM output |
| Right drive group | Motor direction | D7 | Digital output |
| Left drive group | Motor direction | D8 | Digital output |
| Remote control | IR receiver | D9 | Timing-sensitive digital input |
| Servo system | Servo Z | D10 | Servo-control PWM output |
| Servo system | Servo Y | D11 | Servo-control PWM output |
| Ultrasonic sensor | Echo | D12 | Digital pulse-width input |
| Ultrasonic sensor | Trigger | D13 | Digital output |
| Line sensing | Right sensor | A0 | Analog input in factory firmware |
| Line sensing | Middle sensor | A1 | Analog input in factory firmware |
| Line sensing | Left sensor | A2 | Analog input in factory firmware |
| Power monitoring | Battery-voltage sense | A3 | Analog input through the factory monitoring circuit |
| MPU6050 IMU | SDA | A4 | I²C serial-data line |
| MPU6050 IMU | SCL | A5 | I²C serial-clock line |

## Factory Mapping Limitations

- **CONFIRMED — Mapping scope:** The listed pins document the existing Arduino-controlled configuration only.
- **UNRESOLVED — STM32 assignments:** No STM32 GPIO, timer, ADC, I²C, UART, interrupt, or input-capture pins have been approved.
- **PROPOSED — Remapping requirement:** Every factory function will be assigned to the STM32 only after peripheral capability, alternate-function conflicts, physical header access, and voltage compatibility are verified.
- **PROPOSED — Debugging requirement:** STM32 SWD programming and debugging access will be preserved when future pins are selected.
- **UNRESOLVED — Shield direction topology:** The SmartCar Shield's handling of TB6612 AIN2 and BIN2 has not been verified.
- **UNRESOLVED — Signal voltages:** The voltage behavior of shield outputs, sensor outputs, pull-ups, and analog signals has not yet been fully measured.

## Unresolved Electrical and Interface Questions

The following questions must remain unresolved until they are answered through measurement, continuity testing, exact-board documentation, source-code analysis, or other defensible evidence.

- **UNRESOLVED — TB6612 direction topology:** How does SmartCar Shield V1.1 handle the TB6612 AIN2 and BIN2 inputs when the factory firmware exposes only one direction signal for each motor group?
- **UNRESOLVED — Logic compatibility:** Which shield and peripheral signals are safe for direct connection to 3.3 V STM32 or XIAO inputs?
- **UNRESOLVED — TB6612 logic supply:** What voltage powers the TB6612 VCC logic domain on this exact shield?
- **UNRESOLVED — Motor supply:** What voltage reaches the TB6612 VM motor-power domain?
- **UNRESOLVED — Battery range:** What are the battery pack's nominal, fully charged, and loaded operating voltages?
- **UNRESOLVED — Battery-monitor circuit:** What is the onboard voltage-divider ratio, and what is its maximum possible ADC output?
- **UNRESOLVED — Line-sensor outputs:** What voltage ranges do the left, middle, and right line sensors produce over black, white, and intermediate surfaces?
- **UNRESOLVED — MPU6050 pull-ups:** What voltage supplies the existing I²C pull-up resistors?
- **UNRESOLVED — MPU6050 address:** What I²C address is actually detected on the installed hardware?
- **UNRESOLVED — Ultrasonic echo level:** What voltage does the HC-SR04 echo output reach during operation?
- **UNRESOLVED — Motor current:** What current does each individual motor draw during normal operation, startup, and stall?
- **UNRESOLVED — Driver-channel current:** What combined current is demanded by the two motors connected to each TB6612 channel?
- **UNRESOLVED — Complete robot current:** What current does the full factory robot draw while idle, starting, and moving?
- **UNRESOLVED — Controller power:** How will the STM32F407 Discovery board and XIAO ESP32S3 Sense receive stable regulated power?
- **UNRESOLVED — Grounding:** What common-ground and return-current arrangement will be used between the controllers, sensors, shield, and motor-power system?
- **UNRESOLVED — Noise control:** What decoupling, filtering, bulk capacitance, and motor-noise suppression will be required?
- **UNRESOLVED — Connector mapping:** The complete connector-to-connector factory wiring harness has not yet been formally documented.

## Current Safety Gates

### Gate A — STM32 May Connect to the SmartCar Shield

This gate remains closed until all applicable conditions are satisfied:

- The TB6612 input topology is understood to a defensible level.
- Every signal intended for connection has a verified safe voltage range.
- The shared-ground plan has been defined.
- The TB6612 standby signal can be held inactive by default.
- The temporary interface wiring has been documented.
- Resistance and continuity checks pass with power removed.
- STM32 SWD programming and debugging access remains available.

### Gate B — Motors May Be Energized Through STM32 Control

This gate remains closed until all applicable conditions are satisfied:

- PWM and direction outputs have been tested without motors connected.
- The motor-control firmware initializes PWM to zero.
- The TB6612 standby input remains inactive during reset and initialization.
- A reliable motor-stop path has been demonstrated.
- The robot's wheels are elevated from the work surface.
- The chassis is physically restrained.
- Initial duty cycle is low.
- Initial test duration is brief.
- The battery disconnect is immediately accessible.

### Current Gate Status

- **BLOCKED — STM32-to-shield connection:** Gate A has not passed because the electrical interface has not yet been verified.
- **BLOCKED — STM32 motor testing:** Gate B has not passed because PWM, safe initialization, interface wiring, and motor-test protections have not yet been implemented.
- **CONFIRMED — Day 1 hardware state:** No STM32, XIAO, or custom interface wiring is connected to the robot.
