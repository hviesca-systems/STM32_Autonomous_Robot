# Project Risk Register

## Purpose

This document records technical, safety, schedule, integration, and documentation risks that could affect the STM32 Autonomous Robot project.

A listed risk is not proof that a failure has occurred. It identifies a condition that requires investigation, mitigation, monitoring, or acceptance before the affected work proceeds.

## Risk Status Definitions

- **OPEN** — The risk currently requires investigation or mitigation.
- **MONITORING** — Controls are in place, but the risk must continue to be observed.
- **MITIGATED** — Reasonable controls have reduced the risk to an acceptable level.
- **ACCEPTED** — The remaining risk is understood and intentionally accepted.
- **CLOSED** — The risk no longer applies or has been completely resolved.

## Initial Risks

| ID | Risk | Possible Consequence | Current Control | Status |
|---|---|---|---|---|
| R-001 | The working factory robot could be altered before its configuration is fully preserved. | Loss of the known-good reference system and harder troubleshooting. | Preserve the Arduino, factory firmware, wiring, photographs, and baseline documentation before modification. | OPEN |
| R-002 | An unverified 5 V signal could be connected to a 3.3 V STM32 or XIAO input. | Permanent microcontroller damage or unreliable operation. | Verify signal voltages and use appropriate voltage division or level shifting before connection. | OPEN |
| R-003 | Motor current could be routed through a controller or regulator that is not designed to supply it. | Controller resets, overheating, damaged hardware, or fire risk. | Motors must receive power through the motor-power path and motor driver, never through STM32 or XIAO GPIO or board power pins. | OPEN |
| R-004 | Incorrect TB6612 control assumptions could energize motors unexpectedly. | Uncontrolled wheel movement, mechanical damage, or injury. | Require PWM to initialize at zero, keep standby inactive during startup, and use restrained low-duty testing. | OPEN |
| R-005 | Empty repository folders are not tracked by Git. | The intended project structure may not appear after cloning the repository. | Add genuine files to folders as project work begins and verify the cloned repository structure later. | MONITORING |
