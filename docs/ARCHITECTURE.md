# System Architecture

> **Status:** Current intended architecture for the prototype. Confirm all interfaces, pin assignments and power requirements against the actual boards before wiring.

## 1. System overview

The design is divided into two controller nodes:

- **Sensor node:** ESP32-C3 reads the motion sensors and transmits sensor data over Bluetooth.
- **Actuator node:** ESP32-WROOM receives the data, calculates servo targets and drives the PCA9685.

The hand is actuated by five FS90 servos. The mechanical design uses tendon-style line routing and elastic return elements.

## 2. Intended signal flow

```text
8 × GY-521 / MPU-6050 modules
(7 intended active, 1 spare)
             |
             | I²C
             v
       TCA9548A mux
             |
             v
        ESP32-C3
   sensor acquisition,
   calibration/filtering
             |
             | Bluetooth
             v
       ESP32-WROOM
   receive + motion mapping
             |
             | I²C
             v
         PCA9685
             |
       PWM servo signals
             |
       5 × FS90 servos
             |
       Tendon mechanisms
             |
        Robotic hand
```

The diagram represents the intended architecture, not a verified wiring diagram. Final bus addresses, GPIO assignments, Bluetooth profile and servo-channel mapping remain to be documented.

## 3. Sensor subsystem

### MPU-6050 / GY-521

Eight GY-521 modules are included in the planned parts set. Seven are intended for active sensing positions; the remaining module is a spare.

Each IMU provides accelerometer and gyroscope measurements. The firmware must define:
- Physical placement and sensor-to-segment assignment.
- Axis orientation and sign conventions.
- Calibration procedure and neutral/reference pose.
- Filtering and interpretation of acceleration and angular velocity.
- How measured movement is converted into the hand's target pose.

Do not assume raw IMU readings directly correspond to joint angles. Sensor fusion, calibration and mechanical mapping are required.

### TCA9548A

The TCA9548A provides selectable I²C channels for devices sharing the same address. The ESP32-C3 selects the relevant channel before communicating with a sensor. Record the channel-to-sensor mapping in firmware documentation once the physical layout is fixed.

## 4. Sensor-side controller: ESP32-C3

Responsibilities:
1. Initialise the I²C bus and TCA9548A.
2. Detect and initialise each active MPU-6050.
3. Acquire and validate sensor readings.
4. Apply calibration and filtering.
5. Package readings in a defined message format.
6. Transmit messages over Bluetooth to the actuator node.
7. Report missing sensors and communication faults.

The exact ESP32-C3 board variant, GPIO pinout, sampling rate and Bluetooth protocol are still to be finalised.

## 5. Wireless link

Bluetooth is the intended link between the ESP32-C3 sensor node and ESP32-WROOM actuator node.

The protocol should define:
- Message framing and version.
- Sensor identifiers and data ordering.
- Units, scaling and signedness.
- Sequence number or timestamp.
- Connection and timeout behaviour.
- Handling of incomplete, stale or invalid packets.

The actuator controller should not continue indefinitely using stale sensor data. Define a safe timeout behaviour before integration.

## 6. Actuator-side controller: ESP32-WROOM

Responsibilities:
1. Establish and maintain the Bluetooth connection.
2. Validate incoming sensor messages.
3. Convert sensor data into target hand positions.
4. Apply per-servo calibration and software travel limits.
5. Send commands to the PCA9685.
6. Handle communication loss and actuator faults.

Keep the sensor values, mapped joint targets and final servo pulse commands as separate variables so the system can be debugged.

## 7. Servo driver and actuators

### PCA9685

The PCA9685 generates servo control pulses for the actuator channels. The ESP32-WROOM communicates with it over I²C.

The planned hand uses five FS90 servos. Create a channel map recording:
- Servo channel.
- Mechanical function / finger.
- Direction.
- Neutral pulse.
- Minimum and maximum safe pulse.
- Calibration offset.

Do not assume identical pulse limits across all servo units.

### Mechanical transmission

Nylon line or braided tendon cord transfers servo movement to the finger mechanisms. Elastic elements provide return force. Final routing, attachment points, pretension and travel stops must be recorded with the CAD revision.

## 8. Power architecture

The design includes LM2596 adjustable buck converter modules. Their final number, input source, output rails and current capacity must be determined from the actual load requirements.

Important rules:
- Do not power servos from the ESP32 3.3 V rail.
- Verify each buck converter's output with a multimeter before connecting a load.
- Size servo power for simultaneous movement and stall-current transients.
- Confirm the converter's thermal and current limits in the actual installation.
- Provide suitable wiring, connectors, decoupling and a power disconnect.
- Ensure signal grounds are referenced correctly between controller and actuator circuits.

The €90.80 purchase budget is recorded in the BOM; it is not a substitute for an electrical power-budget calculation.

## 9. Firmware architecture

Suggested logical modules:

### ESP32-C3 firmware
- `i2c_manager` — I²C and TCA9548A channel selection.
- `imu_driver` — MPU-6050 initialisation and raw acquisition.
- `imu_calibration` — bias and reference-pose calibration.
- `motion_processing` — filtering and sensor interpretation.
- `bluetooth_sender` — message encoding and transmission.
- `diagnostics` — sensor and link status.

### ESP32-WROOM firmware
- `bluetooth_receiver` — connection and packet reception.
- `packet_validation` — message integrity and freshness checks.
- `motion_mapping` — sensor data to target hand pose.
- `servo_calibration` — per-channel limits and offsets.
- `pca9685_driver` — servo command output.
- `safety_state` — timeout and fault response.

These are proposed module boundaries, not files that already exist.

## 10. Decisions and tests still required

- Exact ESP32-C3 and ESP32-WROOM board variants.
- Final active sensor locations and TCA9548A channel map.
- Sensor sample rate and calibration method.
- Bluetooth transport and message schema.
- Final PCA9685 I²C address and servo-channel map.
- FS90 pulse limits and mechanical travel limits.
- Battery/input source and LM2596 output configuration.
- Measured current draw and converter temperature under load.
- Defined safe response to wireless disconnection.
