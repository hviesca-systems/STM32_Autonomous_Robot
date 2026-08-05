# Factory Baseline Media

## Purpose

This folder stores visual evidence of the ELEGOO Smart Robot Car V4.0 in its working factory configuration before STM32F407G-DISC1 or XIAO ESP32S3 Sense integration begins.

The photographs support the written factory baseline but do not replace electrical measurements, continuity checks, datasheets, schematics, or controlled functional tests.

## Required Baseline Views

The initial baseline media set should include:

1. Full robot top view
2. Full robot left-side view
3. Full robot right-side view
4. Full robot front view
5. Full robot rear view
6. Arduino Uno and SmartCar Shield installation
7. SmartCar Shield component and connector layout
8. Motor-driver identification markings
9. Battery holder and power connections
10. Ultrasonic sensor and servo assembly
11. Line-sensor arrangement beneath the chassis
12. Camera module and factory ESP32 installation
13. Motor wiring and left/right motor-group connections
14. Overall cable-routing condition

## Filename Convention

Use lowercase descriptive filenames with underscores:

`factory_baseline_<subject>_<view>_YYYY-MM-DD.jpg`

Examples:

- `factory_baseline_robot_top_2026-07-31.jpg`
- `factory_baseline_shield_connectors_2026-07-31.jpg`
- `factory_baseline_motor_driver_markings_2026-07-31.jpg`
- `factory_baseline_line_sensors_bottom_2026-07-31.jpg`

Do not use vague filenames such as:

- `photo1.jpg`
- `robotpic.jpg`
- `IMG_4837.jpg`

## Evidence Requirements

Each photograph should:

- Be in focus
- Use sufficient lighting
- Show the relevant component without unnecessary obstruction
- Preserve connector orientation
- Show wire colors when possible
- Avoid moving or disconnecting factory wiring merely to obtain a picture
- Avoid exposing personal information or unrelated background material

## Evidence Limitations

A photograph may confirm physical presence, orientation, labeling, or visible routing.

A photograph alone does not confirm:

- Signal voltage
- Current capacity
- Electrical continuity
- Hidden PCB traces
- Correct firmware behavior
- Safe logic-level compatibility
- Motor-driver internal topology

Those claims require separate documentation, authoritative references, inspection, or measurement.

## Current Status

- Baseline folder created
- Media requirements documented
- Eight factory-baseline photographs archived
- SmartCar Shield temporarily removed for Arduino Uno documentation
- SmartCar Shield restored to its original position and orientation
- Factory power-on, Wi-Fi phone control, and camera streaming reconfirmed after restoration
- STM32 and XIAO integration not started
