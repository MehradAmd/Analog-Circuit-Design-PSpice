# Analog-Circuit-Design-PSpice
# Multi-Stage Audio Amplifier & Cascode Current Mirror (PSpice)

This project covers two analog circuit designs simulated in OrCAD PSpice:
1. **Multi-Stage BJT Audio Amplifier:** Designed to amplify a low-level microphone signal (`30L32S9767VS`) to drive a $4\,\Omega$ speaker (`Visaton FR 10`) at $0.5\text{W} - 1\text{W}$.
2. **Current Mirror Analysis:** A DC sweep comparison between a standard BJT current mirror and a cascode current mirror to evaluate output resistance and Early effect mitigation.

---

## Part 1: Multi-Stage Audio Amplifier

### Design Specifications
* **Supply Voltage:** $12\text{V DC}$
* **Input Signal:** $20\text{mV}$ amplitude, $1\text{kHz}$ sine wave (`V3`) with $2.5\text{k}\Omega$ source resistance (`R8`)
* **Load:** $4\,\Omega$ (`R11`)
* **Input Impedance:** $>20\text{k}\Omega$

### Circuit Topology
The amplifier is divided into four AC-coupled stages:
* **Input Buffer (`Q1` - `Q2N2222`):** Common-Collector (emitter follower) providing high input impedance to avoid loading the microphone.
* **Voltage Gain (`Q2`, `Q3` - `Q2N2222`):** Two Common-Emitter stages with emitter degeneration and bypass capacitors ($100\mu\text{F}$ and $470\mu\text{F}$) for stable biasing and sufficient voltage gain.
* **Output Stage (`Q4`, `Q5` - `TIP41C`):** Darlington pair configured as an emitter follower to supply the required load current through a $1000\mu\text{F}$ coupling capacitor (`C7`).

### Results
* **AC Sweep:** Flat mid-band gain across the audio spectrum ($100\text{Hz} - 100\text{kHz}$).
* **Transient Analysis:** At $1\text{kHz}$ with a $20\text{mV}$ input, the output across the $4\,\Omega$ load reaches $\approx 1.3\text{V}$ peak without clipping.

![Amplifier Schematic](./images/amp_schematic.png)
![Amplifier Waveforms](./images/amp_results.png)

---

## Part 2: Simple vs. Cascode Current Mirror

### Setup
Both circuits use `Q2N2222` transistors biased from an $8\text{V DC}$ supply (`V1`). The output collector voltage (`V2`) is swept from $0\text{V}$ to $8\text{V}$ (DC Sweep) to observe the output current stability ($I_{out} \approx 1\text{mA}$).

* **Simple Current Mirror:** $R_1 = 7.3\text{k}\Omega$
* **Cascode Current Mirror:** $R_1 = 6.6\text{k}\Omega$

### Observations
* **Simple Mirror (`IC(Q2)`):** Exhibits a noticeable positive slope as $V_2$ increases from $1\text{V}$ to $8\text{V}$ due to the Early effect (finite output resistance $r_o$).
* **Cascode Mirror (`IC(Q4)`):** Remains flat once $V_2$ exceeds $\approx 0.8\text{V}$, demonstrating a significantly higher output resistance ($R_{out} \approx \beta r_o$) and better current regulation.

| Simple Current Mirror | Cascode Current Mirror |
| :---: | :---: |
| ![Simple Mirror](./images/simple_mirror_sch.png) | ![Cascode Mirror](./images/cascode_mirror_sch.png) |
| ![Simple Mirror Plot](./images/simple_mirror_plot.png) | ![Cascode Mirror Plot](./images/cascode_mirror_plot.png) |

---

## Repository Structure
* `*.opj` / `*.dsn` — OrCAD Capture project and schematic files
* `images/` — Circuit schematics and PSpice simulation plots
* `docs/` — Full design calculations and lab report (PDF)
ct and schematic files
* `docs/` — Full design calculations and simulation report (PDF)
