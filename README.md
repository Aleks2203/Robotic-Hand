# Robotic Hand

A custom sensor-driven robotic hand project built around an ESP32-based control system, inertial motion sensors, servo actuation and a 3D-printed mechanical assembly.

The project is intended to translate hand/arm movement into corresponding movement of a robotic hand. The current design separates the sensor-side controller from the actuator-side controller: multiple MPU-6050 modules feed an ESP32-C3 sensor node, which communicates wirelessly with an ESP32-WROOM controller. The WROOM commands a PCA9685 servo driver connected to the hand's FS90 servos.

> **Project status:** Prototype development. This repository documents the current intended design and build plan. Components, wiring, firmware and mechanisms should only be marked complete once physically tested.

## Project at a glance

| Item | Current design |
|---|---|
| Project | Sensor-controlled robotic hand and forearm |
| Sensor modules | 8 × GY-521 / MPU-6050 modules planned; 7 intended for active sensing, 1 spare |
| Sensor-side controller | ESP32-C3 |
| Wireless link | Bluetooth between sensor node and actuator controller |
| Actuator-side controller | ESP32-WROOM |
| Servo driver | PCA9685 |
| Hand actuators | 5 × FS90 servos (already owned) |
| Power conversion | LM2596 adjustable buck converter module(s), final count/configuration to be confirmed |
| Mechanical construction | 3D-printed hand/forearm parts with tendon-style line routing and elastic return elements |
| Current component budget | **€90.80** for the planned purchase basket, excluding owned/reusable equipment and filament as detailed in the BOM |

## How it is intended to work

1. The MPU-6050 modules measure movement and orientation at their respective positions.
2. The sensor-side ESP32-C3 reads the sensors over I²C. A TCA9548A multiplexer is used to manage multiple sensors that share the same I²C address.
3. The ESP32-C3 processes or packages the sensor readings and sends the data over Bluetooth.
4. The ESP32-WROOM receives the data and maps it to target positions for the hand.
5. The WROOM sends servo commands to the PCA9685.
6. The PCA9685 generates the control signals for the five FS90 servos, which actuate the hand mechanism.

This is the intended signal path; the final protocol, sensor mapping, calibration and timing will be documented after implementation and testing.

## Hardware

### Main electronics

- ESP32-C3 development board — sensor acquisition and wireless transmission.
- ESP32-WROOM development board — receiver and actuator-side control.
- GY-521 modules containing MPU-6050 IMUs — motion sensing.
- TCA9548A I²C multiplexer — sensor bus expansion.
- PCA9685 16-channel PWM driver — servo signal generation.
- LM2596 buck converter module(s) — regulated power conversion, subject to the final power design.
- Capacitors, jumper wires, power wiring, connectors, USB cables and a power switch.

### Actuation and mechanical parts

- 5 × FS90 micro servos — already owned; excluded from the €90.80 purchase total.
- Nylon line / braided tendon cord — mechanical force transmission.
- Elastic bands — return force for the mechanism.
- Fasteners and linkage hardware.
- 3D-printed palm, fingers, forearm and mounting parts.

See [the bill of materials](docs/BILL_OF_MATERIALS.md) for quantities, purchasing status, exclusions and the project budget.

## Repository structure

```text
Robotic-Hand/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BILL_OF_MATERIALS.md
│   └── ROADMAP.md
├── firmware/
│   ├── src/
│   └── include/
├── hardware/
│   ├── cad/
│   ├── electronics/
│   └── wiring/
└── media/
```

- **docs/** — design notes, bill of materials and project roadmap.
- **firmware/** — embedded source code and shared headers.
- **hardware/cad/** — hand, forearm, brackets and other CAD models.
- **hardware/electronics/** — circuit diagrams, board layouts and component notes.
- **hardware/wiring/** — wiring diagrams, pin maps and harness documentation.
- **media/** — build photographs, renders and demonstration media.

Empty directories are retained with `.gitkeep` files until project files are added.

## Development stages

1. **Mechanical design:** finish the hand geometry, tendon routing, servo mounts and return elements.
2. **Sensor hardware:** connect the MPU-6050 modules through the TCA9548A and verify every sensor address and axis orientation.
3. **Sensor firmware:** read, calibrate and filter the IMU data on the ESP32-C3.
4. **Wireless communication:** establish a reliable Bluetooth data format and receiver on the ESP32-WROOM.
5. **Actuator control:** configure the PCA9685 and calibrate the five FS90 servo channels.
6. **Integration:** map sensor motion to bounded servo targets and test the complete assembly.
7. **Validation:** record repeatability, response, range of motion, power behaviour and known limitations.

See [the roadmap](docs/ROADMAP.md) for the task checklist.

## Safety and engineering notes

- Do not power servos from the ESP32's 3.3 V output.
- Design the servo supply around the actual voltage and combined current demand of the selected servos, including startup and stall conditions.
- Use a common signal reference between controller and servo supply where required by the circuit.
- Verify buck-converter output voltage with a multimeter before connecting electronics.
- Test servos initially with the mechanism clear and travel limits constrained.
- Keep fingers clear of linkages and pinch points during powered tests.
- Do not assume the nominal range of a servo is safe for the printed mechanism; calibrate limits individually.

## Documentation

- [System architecture](docs/ARCHITECTURE.md)
- [Bill of materials and €90.80 budget](docs/BILL_OF_MATERIALS.md)
- [Development roadmap](docs/ROADMAP.md)

## Project status and contribution

This is an independently developed engineering project. The design is expected to evolve as the prototype is built. Please distinguish between planned, purchased, received, tested and installed components; a part appearing in the design does not by itself mean it has been tested.

No open-source licence has been applied. Unless a licence is added, the project remains under the author's copyright and all rights are reserved.
