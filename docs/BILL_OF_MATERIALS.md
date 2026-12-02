# Bill of Materials and Project Budget

> **Recorded purchase-basket budget: €90.80.** The two MG90 servos are now included in the design parts list. Their individual prices were not available in the retained itemised record, so this document does not invent a new total or per-item price allocation. Confirm whether their cost is already included in the original €90.80 basket when checking receipts.

## 1. Budget summary

| Budget item | Amount / treatment |
|---|---:|
| Recorded planned parts and consumables basket | **€90.80** |
| 5 × FS90 servos | Already owned; excluded |
| 2 × MG90 servos | Added to the design; verify against the original basket/receipt |
| Soldering iron | Reusable workshop equipment; excluded |
| Multimeter | Reusable test equipment; excluded |
| Existing wire | Already available; excluded from new-purchase costing |
| 3D-printing filament | Excluded |
| **Recorded project-parts total** | **€90.80, subject to confirming MG90 pricing** |

The €90.80 figure is the recorded purchase-basket total, not a newly verified market quotation. A previous broader estimate of approximately €97 referred to a different total/allowance. Do not add the €112 workshop-equipment figure to this total.

## 2. Planned purchased parts

| Component | Planned quantity | Purpose / notes |
|---|---:|---|
| GY-521 modules with MPU-6050 IMUs | 8 | Mounted on the glove; 7 intended for active sensing positions, 1 spare |
| ESP32-C3 development board | 1 | Mounted on the glove; sensor acquisition and Bluetooth transmission |
| ESP32-WROOM development board | 1 | Robotic-hand controller; receives glove data and controls actuators |
| TCA9548A I²C multiplexer | 1 | Mounted on the glove; selects between same-address IMU modules |
| PCA9685 PWM servo driver | 1 | Robotic-hand assembly; generates control pulses for the servos |
| FS90 micro servos | 5 | Already owned; robotic-hand actuators |
| MG90 micro servos | 2 | Additional robotic-hand actuators |
| LM2596 adjustable buck converter module(s) | TBD | Regulated power conversion; final rail design pending |
| Jumper wires | As required | Prototype signal wiring |
| Capacitors | As required | Supply decoupling / transient support; final values to be confirmed |
| Heat-shrink tubing | As required | Insulation and harness finishing |
| USB cable(s) | As required | Programming and/or power, depending on board |
| Power switch | 1 planned | Accessible system power control |
| Battery / power source and holder | TBD | Must be selected to suit final voltage and current requirements |
| Glove | 1 | Wearable platform for the ESP32-C3, multiplexer and IMUs |
| Flexible wiring / strain relief | As required | Glove-mounted sensor interconnects |
| Nylon line / braided tendon cord | As required | Mechanical force transmission |
| Elastic bands | As required | Return force for the finger mechanism |
| Fasteners and linkage hardware | As required | Mechanical assembly |
| Connectors and power wiring | As required | Final harness; some wire already owned |

## 3. Physical arrangement

### Wearable glove
The user wears the glove on their hand. The following electronics are mounted on the glove:
- 1 × ESP32-C3 sensor controller.
- 1 × TCA9548A I²C multiplexer.
- 8 × GY-521 / MPU-6050 modules (7 active positions and 1 spare).

The IMUs measure the user's hand movement. The ESP32-C3 reads them through the multiplexer and sends the processed or packaged data to the robotic-hand controller over Bluetooth.

### Robotic-hand assembly
The separate robotic hand contains:
- 1 × ESP32-WROOM controller.
- 1 × PCA9685 servo driver.
- 5 × FS90 servos.
- 2 × MG90 servos.

The WROOM receives the glove data and commands the seven actuators through the PCA9685.

## 4. Already owned or excluded

| Item | Treatment |
|---|---|
| 5 × FS90 servos | Already owned; not included in the €90.80 purchase total |
| Soldering iron | Reusable workshop equipment; excluded |
| Multimeter | Reusable test equipment; excluded |
| Existing wire | Already available; not counted as a new purchase |
| 3D-printing filament | Explicitly excluded from the €90.80 total |

The two MG90 servos are additional to the five FS90 servos. Confirm their purchase price and whether they were part of the original €90.80 basket before treating that figure as a final all-in total.

## 5. Price-recording note

The overall €90.80 total is retained from the project budget. The exact per-item prices and supplier breakdown are not present in the available record. Do not divide or allocate the total across line items by estimation. When the original basket or receipts are available, add columns for supplier, part number, unit price, quantity and line total, then verify the sum and update the budget if the MG90 servos were an additional purchase.

## 6. Electrical selection checks

Before purchasing or powering the system:
1. Confirm the exact ESP32 board variants and logic levels.
2. Confirm that the TCA9548A and IMU boards are wired to compatible I²C voltage levels.
3. Confirm the LM2596 input/output range and practical current/thermal limits.
4. Determine servo supply voltage and simultaneous current demand for all five FS90 and two MG90 servos.
5. Do not power servos from the ESP32 3.3 V rail.
6. Verify all regulated outputs with a multimeter before connecting the boards.

## 7. Purchasing and build status

Use these labels when updating the table:
- **Planned** — part is in the design.
- **Ordered** — order placed.
- **Received** — physically received.
- **Tested** — independently tested.
- **Installed** — fitted to the prototype.

Do not mark a component as tested or installed merely because it appears in the design.
