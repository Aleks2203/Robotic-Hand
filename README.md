# Robotic Hand

An experimental robotics project to develop a sensor-driven, servo-actuated robotic hand and forearm.

> **Status:** In development. This README describes the intended design. Hardware integration and firmware behaviour are not yet claimed as complete.

## Goals

- Develop a mechanically functional hand and forearm.
- Map sensed movement or gestures to servo positions.
- Keep sensing, actuation and control modular for testing.
- Document design decisions, wiring, firmware and test results.

## Intended electronics

| Subsystem | Planned components | Purpose |
|---|---|---|
| Controller | ESP32-C3 / ESP32-WROOM | Main control and communications |
| Servo driver | PCA9685 | Multi-channel PWM signal generation |
| I²C expansion | TCA9548A, if required | Connect devices with shared I²C addresses |
| Motion sensing | MPU6050 or compatible IMU | Measure movement and orientation |
| Actuation | FS90S / MG90S-class servos | Operate the hand mechanism |

Final quantities, pin assignments, servo allocation and power requirements remain to be verified against the finished mechanical design.

## Planned repository layout

- `docs/ARCHITECTURE.md` — system architecture and design decisions
- `docs/BILL_OF_MATERIALS.md` — component inventory and purchasing status
- `docs/ROADMAP.md` — development milestones
- `hardware/` — CAD models, drawings and fabrication files
- `firmware/` — embedded software

## Development plan

1. Finalise the hand mechanism and servo mounting.
2. Establish and verify the power-distribution design.
3. Test each servo, driver and sensor independently.
4. Implement sensor acquisition and motion mapping.
5. Integrate the system, calibrate it and record repeatable tests.

## Electrical and mechanical safety

- Never power servos from the ESP32's 3.3 V rail.
- Size the servo supply for the combined load, including startup and stall-current demand.
- Use a common signal ground between the controller and servo supply.
- Check mechanical travel and pinch points during low-speed initial tests.

## Project status

Component choices and architecture may change as prototypes are built and tested. Items marked *planned* or *TBD* are not yet verified.

No licence has been added. Unless a licence is included, all rights remain reserved.
