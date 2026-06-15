# DC-DC Boost Converter Simulation using LTspice

## Overview
This project presents the design and simulation of a **DC-DC Boost Converter** in **LTspice**. A boost converter is a switching power supply that increases a lower input voltage to a higher output voltage.

The converter uses PWM-controlled switching through a MOSFET, along with an inductor, diode, and capacitor to achieve voltage step-up efficiently.

---

## Circuit Components

| Component | Value/Part Number | Function |
|-----------|------------------|----------|
| V1 | 4–6 V DC Input | Input voltage source |
| L1 | 150 µH | Stores energy during switching |
| M1 | BSZ065N03LS | Switching MOSFET |
| D1 | MBRS1100 | Schottky diode for fast switching |
| C1 | 470 µF | Output voltage smoothing |
| R1 | 1 Ω | Load resistor |
| R2 | 39 kΩ | Feedback resistor |
| R3 | 10 kΩ | Feedback resistor |
| U1 | Comparator | Output voltage regulation |
| V2 | PWM Source | Generates switching pulses |

---

## Working Principle

1. When the MOSFET turns **ON**, current flows through the inductor, storing energy in its magnetic field.
2. When the MOSFET turns **OFF**, the inductor releases stored energy through the diode to the output capacitor and load.
3. This process boosts the output voltage above the input voltage.
4. The feedback network and comparator help regulate the output voltage.

The ideal boost converter relation is:

**Vout = Vin / (1 − D)**

where:
- **Vin** = Input voltage
- **Vout** = Output voltage
- **D** = Duty cycle of the PWM signal

This equation shows that increasing the duty cycle increases the output voltage, enabling the converter to step up the input voltage.

## Simulation Parameters

- Duty Cycle (**D**) = **0.67**
- Switching Period (**Ts**) = **0.04 ms**
- Transient Analysis = **10 ms**

---

## Applications

- Battery-powered devices
- Renewable energy systems
- LED drivers
- Portable electronics
- Power management circuits

---

## Conclusion

This LTspice simulation demonstrates the operation of a PWM-controlled boost converter and highlights the principles of energy storage, voltage boosting, and feedback-based regulation in power electronics.
