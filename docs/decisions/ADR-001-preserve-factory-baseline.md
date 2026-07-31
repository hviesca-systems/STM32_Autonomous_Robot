# ADR-001: Preserve the Factory Robot Baseline

## Status

Accepted

## Date

July 31, 2026

## Context

The ELEGOO Smart Robot Car V4.0 currently operates in its factory configuration.

The Arduino Uno R3 and SmartCar Shield remain installed, factory Wi-Fi phone control works, and factory camera streaming works. The STM32F407G-DISC1 and XIAO ESP32S3 Sense have not yet been electrically integrated into the robot.

Replacing or modifying the factory controller, wiring, or firmware before documenting the working system could remove the known-good reference needed for later troubleshooting and comparison.

## Decision

The working factory robot configuration will be preserved as the project baseline before STM32 or XIAO integration begins.

The Arduino Uno, SmartCar Shield, factory wiring, and existing firmware will remain unchanged until the relevant configuration, signals, voltages, interfaces, and safety conditions have been documented and verified.

Future modifications must be performed incrementally and must not be described as successful until they have been physically tested and documented.

## Rationale

Preserving the factory system provides:

- A known-good operational reference
- A comparison point for future STM32 behavior
- Evidence that the robot functioned before modification
- A safer troubleshooting process
- A recovery path if a new subsystem fails
- Clear separation between confirmed factory capability and proposed custom capability

## Consequences

### Positive consequences

- Future faults can be compared against a documented working baseline.
- Hardware changes will be more deliberate and traceable.
- Project claims will remain evidence-based.
- The risk of permanently losing the original working configuration is reduced.

### Negative consequences

- STM32 integration cannot begin immediately.
- Additional documentation and investigation are required before hardware modification.
- The Arduino and factory electronics must remain installed during the early project stages.

## Review Condition

This decision may be reviewed after the factory configuration, wiring, electrical interfaces, firmware status, and recovery process have been sufficiently documented.
