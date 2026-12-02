# Bill of Materials

> **Status:** Working inventory. This is a planning document, not a verified purchase list. Quantities, exact board variants and prices must be confirmed before ordering.

| Item | Candidate / description | Qty. | Status / notes |
|---|---|---:|---|
| Main controller | ESP32-C3 or ESP32-WROOM board | TBD | Select one final controller configuration |
| Servo driver | PCA9685 PWM driver board | TBD | Quantity depends on servo channel count and layout |
| I²C multiplexer | TCA9548A | TBD | Only needed if address conflicts or bus layout require it |
| Motion sensor | MPU6050 / compatible IMU | TBD | Confirm exact module and address |
| Servos | FS90S / MG90S-class | TBD | Final model and count depend on joint loads and geometry |
| Power supply | Regulated supply matched to selected servos | TBD | Size from total load and transient demand |
| Wiring | Jumper wires and suitable power conductors | TBD | Signal and servo-power wiring must be rated appropriately |
| Connectors | Board, servo and power connectors | TBD | Match final wiring harness |
| Mechanical parts | Printed hand and forearm components | TBD | Track material, print settings and revision |
| Fasteners | Screws, nuts, inserts and linkage hardware | TBD | Confirm after CAD detailing |
| Soldering supplies | Solder, flux and heat-shrink | TBD | For reliable permanent connections |
| Test equipment | Multimeter | TBD | Useful for continuity and voltage checks |

## Purchasing rules

1. Confirm exact board and module dimensions before ordering.
2. Check logic voltage and I²C compatibility.
3. Check each servo's operating voltage, stall current, dimensions and torque.
4. Calculate the power budget from the actual servo selection.
5. Avoid treating a component as purchased or tested until its status is updated below.

## Suggested status values

- **Planned** — intended for the design.
- **Ordered** — order placed, not yet received.
- **Received** — physically received.
- **Tested** — independently tested.
- **Installed** — integrated into the prototype.

Add supplier, part number, quantity, unit price and date purchased when those details are confirmed.
