# Development Roadmap

> **Status:** Active prototype planning. Tick a task only when the work has actually been completed and, where applicable, tested.

## 1. Mechanical design

- [ ] Finalise palm, finger and forearm geometry.
- [ ] Define joint axes, tendon paths and elastic return arrangement.
- [ ] Confirm mounting positions for five FS90 and two MG90 servos.
- [ ] Define cable routing and strain relief.
- [ ] Add mechanical travel stops and check pinch points.
- [ ] Record CAD revision and print settings.

## 2. Wearable glove and sensor hardware

- [ ] Select and prepare the glove.
- [ ] Define mounting positions for the ESP32-C3, TCA9548A and IMUs on the glove.
- [ ] Confirm the seven active MPU-6050 sensor positions.
- [ ] Keep the eighth IMU as a spare unless the design changes.
- [ ] Assign each active sensor to a TCA9548A channel.
- [ ] Confirm the ESP32-C3 pin map and I²C wiring.
- [ ] Route and secure flexible wiring without restricting hand movement.
- [ ] Verify every sensor is detected independently.
- [ ] Record sensor axis orientation and mounting reference.

## 3. Sensor firmware and calibration

- [ ] Initialise the TCA9548A and each active IMU.
- [ ] Implement raw accelerometer and gyroscope acquisition.
- [ ] Establish a repeatable neutral-pose calibration while wearing the glove.
- [ ] Implement filtering and sensor interpretation.
- [ ] Define a versioned Bluetooth message format.
- [ ] Test sensor data integrity and update rate.

## 4. Wireless and actuator controller

- [ ] Configure Bluetooth communication between glove-mounted ESP32-C3 and robotic-hand ESP32-WROOM.
- [ ] Implement packet validation and stale-data detection.
- [ ] Establish the WROOM-to-PCA9685 I²C connection.
- [ ] Map five FS90 and two MG90 servos to PCA9685 channels.
- [ ] Calibrate neutral positions and safe pulse limits for each servo.
- [ ] Define safe behaviour on link loss or invalid sensor data.

## 5. Power and wiring

- [ ] Confirm the battery / input source.
- [ ] Finalise LM2596 converter count and output rails.
- [ ] Calculate servo current demand and supply margin for all seven servos.
- [ ] Verify converter output voltages before connecting electronics.
- [ ] Document common-ground and distribution arrangement.
- [ ] Inspect wiring, connectors, insulation and power switch.

## 6. Integration and testing

- [ ] Test the glove sensor node independently.
- [ ] Test Bluetooth communication without servo movement.
- [ ] Test each servo independently with safe travel limits.
- [ ] Integrate the mechanical tendons and elastic returns.
- [ ] Test one finger at a time.
- [ ] Integrate all seven servo channels.
- [ ] Tune glove-sensor-to-robotic-hand mapping.
- [ ] Record repeatability, response, range of motion and power behaviour.

## 7. Repository and release quality

- [ ] Add firmware source and build instructions.
- [ ] Add final glove sensor-placement diagram.
- [ ] Add final wiring diagrams and pin maps.
- [ ] Add CAD files and revision notes.
- [ ] Add photographs of the build.
- [ ] Add measured test results.
- [ ] Update the BOM with exact supplier prices and receipts.
- [ ] Add a licence only if the author intends to grant reuse rights.

## Change log

- **2026-12-02:** Initial roadmap and repository documentation.
- **2026-12-02:** Documented the glove-mounted ESP32-C3, TCA9548A and MPU-6050 sensor assembly, Bluetooth link, ESP32-WROOM actuator controller, PCA9685 and five-FS90/two-MG90 actuator configuration.
