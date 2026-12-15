# Power and Analog Electronics – PSpice

A collection of analog and power electronics circuit design and simulation projects implemented in **OrCAD Capture / PSpice**. This repository covers fundamental analog integrated-circuit building blocks—such as current mirrors, differential amplifiers, and frequency-compensated operational amplifiers—as well as high-power MOSFET switching behavior and gate-drive optimization.

---

## Projects Overview

| # | Project | Key Concepts & Analyses | Directory |
|---:|---|---|---|
| 01 | **Multi-Stage Audio Amplifier & Cascode Current Mirror** | Cascode current mirror biasing, multi-stage amplification, DC operating point, AC frequency response, transient analysis | [01-Amplifier-Casscode](./01-Amplifier-Casscode) |
| 02 | **Active-Load Differential Pair** | Differential-to-single-ended conversion, active current-mirror load, differential & common-mode gain, CMRR, small-signal analysis | [03-Active-Load-Differential-Pair](./03-Active-Load-Differential-Pair) |
| 03 | **Two-Stage Miller Op-Amp** | Two-stage CMOS/transistor op-amp topology, Miller compensation capacitor, phase margin, gain-bandwidth product (GBW), Bode plots | [04-Two-Stage-Miller-OpAmp](./04-Two-Stage-Miller-OpAmp) |
| 04 | **Power MOSFET Switching** | Inductive/resistive switching transients, gate-resistance ($R_G$) parametric sweep, switching vs. conduction energy loss, asymmetric diode–resistor gate drive | [05Power-MOSFET-Switching](./05Power-MOSFET-Switching) |

---

## Repository Structure
```text
.
├── 01-Amplifier-Casscode/              # Multi-stage audio amplifier & cascode current mirror
├── 03-Active-Load-Differential-Pair/   # Differential pair with active load
├── 04-Two-Stage-Miller-OpAmp/          # Two-stage Miller-compensated operational amplifier
├── 05Power-MOSFET-Switching/           # Power MOSFET switching & asymmetric gate-drive analysis
├── LICENSE                             # MIT License
└── README.md                           # Repository documentation
