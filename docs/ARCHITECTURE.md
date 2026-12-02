# System Architecture

> **Status:** Initial design notes. This document records the intended architecture, not a claim that the hardware has been assembled or validated.

## 1. System overview

The intended system consists of a microcontroller, motion-sensing inputs, servo-control electronics and a mechanically articulated hand.

Conceptual signal flow:

```text
Motion / gesture sensors
          |
          v
   ESP32 controller
          |
       I2C bus
          |
    PCA9685 driver(s)
          |
      Servo motors
          |
   Hand mechanisms
```

A TCA9548A I²C multiplexer may be used if multiple devices share an address that cannot be changed. Its inclusion and channel allocation should be confirmed against the final sensor and driver arrangement.

## 2. Controller

Candidate controllers:
- ESP32-C3
- ESP32-WROOM-based ESP32 board

The final choice should account for available GPIO, I²C interfaces, memory, wireless requirements, board dimensions and firmware support. Record the exact board model before fixing the pin map.

## 3. Servo control

PCA9685 boards are intended to generate servo control pulses over I²C. The microcontroller should command target positions rather than generate every servo pulse directly.

Before assigning channels, document:
- Servo model and mechanical function.
- Safe pulse range established by testing.
- Neutral position.
- Direction of travel.
- Mechanical end stops and any calibration offsets.

Do not assume every servo has the same pulse range or travel.

## 4. Motion sensing

MPU6050 or compatible IMU modules are candidate motion sensors. The final design must specify sensor placement, axis orientation, address configuration and calibration procedure.

Raw accelerometer and gyroscope readings should be filtered and interpreted in firmware before being mapped to actuator commands.

## 5. Power architecture

The servo supply must be designed separately from the ESP32 logic supply. Servos must not be powered from the ESP32 3.3 V rail.

The power design should document:
- Supply voltage compatible with every selected servo.
- Combined current demand, including transient and stall conditions.
- Wire, connector and distribution-board ratings.
- Appropriate protection and an accessible power disconnect.
- Common signal ground between controller and servo supply.
- Decoupling and noise-management measures.

Do not finalise the supply rating until the servo models and quantities are known.

## 6. Firmware layers

A maintainable firmware structure should separate:
1. Hardware configuration and bus initialisation.
2. Sensor acquisition.
3. Filtering and calibration.
4. Input-to-joint mapping.
5. Servo command generation.
6. Fault handling and diagnostics.

Keep sensor readings, mapped target positions and actual actuator commands distinguishable in logs.

## 7. Mechanical integration

The mechanical design determines servo placement, linkage geometry, joint travel and cable routing. CAD and fabrication files should record revisions and dimensions. Verify clearances and pinch points before powered testing.

## 8. Decisions still to be verified

- Exact controller board and pin assignments.
- Number and model of servos.
- Number and placement of IMUs.
- Whether an I²C multiplexer is necessary.
- Servo supply voltage and current capacity.
- Joint-to-servo mapping and calibration limits.
- Communications and user-input method.
