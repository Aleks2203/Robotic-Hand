# Bill of Materials and Project Budget

> **Budget recorded from the project plan: €90.80.** This is the planned purchase-basket total, not a verified current market quotation. Individual line prices were not available in the retained itemised record, so they are deliberately not invented here.

## 1. Budget summary

| Budget item | Amount / treatment |
|---|---:|
| Planned parts and consumables purchase basket | **€90.80** |
| 5 × FS90 servos | Already owned; excluded |
| Soldering iron | Reusable workshop equipment; excluded |
| Multimeter | Reusable test equipment; excluded |
| Existing wire | Already available; excluded from new-purchase costing |
| 3D-printing filament | Excluded |
| **Recorded project-parts total** | **€90.80** |

A previous broader estimate of approximately €97 referred to a different total/allowance. This document records the specific €90.80 figure requested for the planned parts basket. Do not add the €112 workshop-equipment figure to this total.

## 2. Planned purchased parts

The following list captures the components and consumables in the current design. Quantities are marked where the retained project plan specifies them; otherwise they remain to be confirmed against the final wiring and CAD.

| Component | Planned quantity | Purpose / notes |
|---|---:|---|
| GY-521 modules with MPU-6050 IMUs | 8 | 7 intended for active sensing positions, 1 spare |
| ESP32-C3 development board(s) | TBD | Sensor-side controller |
| ESP32-WROOM development board | 1 | Bluetooth receiver and actuator-side controller |
| TCA9548A I²C multiplexer | 1 | Selects between same-address IMU modules |
| PCA9685 PWM servo driver | 1 | Generates control pulses for the hand servos |
| LM2596 adjustable buck converter module(s) | TBD | Regulated power conversion; final rail design pending |
| Jumper wires | As required | Prototype signal wiring |
| Capacitors | As required | Supply decoupling / transient support; final values to be confirmed |
| Heat-shrink tubing | As required | Insulation and harness finishing |
| USB cable(s) | As required | Programming and/or power, depending on board |
| Power switch | 1 planned | Accessible system power control |
| Battery / power source and holder | TBD | Must be selected to suit the final voltage and current requirements |
| Nylon line / braided tendon cord | As required | Mechanical force transmission |
| Elastic bands | As required | Return force for the finger mechanism |
| Fasteners and linkage hardware | As required | Mechanical assembly |
| Connectors and power wiring | As required | Final harness; some wire already owned |

## 3. Already owned or excluded

| Item | Treatment |
|---|---|
| 5 × FS90 servos | Already owned; not included in the €90.80 purchase total |
| Soldering iron | Reusable workshop equipment; excluded |
| Multimeter | Reusable test equipment; excluded |
| Existing wire | Already available; not counted as a new purchase |
| 3D-printing filament | Explicitly excluded from the €90.80 total |

MG90S servos are not part of the current five-servo hand configuration and should not be added to this purchase total unless the mechanical design changes.

## 4. Price-recording note

The overall €90.80 total is retained from the project budget. The exact per-item prices and supplier breakdown are not present in the available record. Do not divide or allocate the total across line items by estimation. When the original basket or receipts are available, add columns for supplier, part number, unit price, quantity and line total, then verify that the sum remains €90.80.

## 5. Electrical selection checks

Before purchasing or powering the system:
1. Confirm the exact ESP32 board variants and logic levels.
2. Confirm that the TCA9548A and IMU boards are wired to compatible I²C voltage levels.
3. Confirm the LM2596 input/output range and practical current/thermal limits.
4. Determine servo supply voltage and simultaneous current demand from the FS90 specifications and measured load.
5. Do not power servos from the ESP32 3.3 V rail.
6. Verify all regulated outputs with a multimeter before connecting the boards.

## 6. Purchasing and build status

Use these labels when updating the table:
- **Planned** — part is in the design.
- **Ordered** — order placed.
- **Received** — physically received.
- **Tested** — independently tested.
- **Installed** — fitted to the prototype.

Do not mark a component as tested or installed merely because it appears in the design.
