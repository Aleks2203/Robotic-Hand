# Development Roadmap

> **Status:** Initial roadmap. Milestones should be marked complete only after the relevant work has been tested and documented.

## 1. Mechanical design

- [ ] Finalise hand and forearm geometry.
- [ ] Define joint axes, travel limits and linkage geometry.
- [ ] Select servo locations and mounting arrangements.
- [ ] Check clearances, cable paths and pinch points.
- [ ] Record CAD revisions and fabrication settings.

## 2. Electronics

- [ ] Select the exact ESP32 board.
- [ ] Confirm PCA9685 quantity and I²C address plan.
- [ ] Confirm whether a TCA9548A is required.
- [ ] Select and document each sensor.
- [ ] Select servos based on measured mechanical requirements.
- [ ] Calculate and document the servo power budget.
- [ ] Build and inspect the wiring harness.

## 3. Component bring-up

- [ ] Verify controller power and programming.
- [ ] Scan and verify I²C devices.
- [ ] Test each sensor independently.
- [ ] Test each servo independently using a suitable external supply.
- [ ] Establish safe pulse limits and neutral positions.
- [ ] Record test results and any component-specific issues.

## 4. Firmware

- [ ] Create a documented hardware configuration.
- [ ] Implement sensor acquisition.
- [ ] Implement calibration and filtering.
- [ ] Define the input-to-joint mapping.
- [ ] Implement bounded servo commands.
- [ ] Add diagnostics and fault handling.

## 5. Integration and validation

- [ ] Integrate electronics with the mechanical assembly.
- [ ] Test individual joints before coordinated movement.
- [ ] Verify travel limits and mechanical clearances.
- [ ] Test repeatability and response to sensor input.
- [ ] Document failures, fixes and measured performance.

## 6. Release documentation

- [ ] Add final wiring diagrams and pin maps.
- [ ] Add CAD and fabrication files.
- [ ] Add firmware build and upload instructions.
- [ ] Replace TBD entries in the bill of materials.
- [ ] Add photos and test evidence.
- [ ] Choose and add a licence if the project is to be licensed.

## Change log

- **2026-12-02:** Initial documentation structure and roadmap created.
