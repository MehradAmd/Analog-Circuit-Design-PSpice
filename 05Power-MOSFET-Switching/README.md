# Power MOSFET Switching Characteristics & Loss Analysis (PSpice)

A comprehensive transient and parametric SPICE simulation study analyzing the switching dynamics, gate-drive resistance effects, power dissipation, and operating-point sensitivities of a high-voltage N-channel power MOSFET in a resistive-load switching topology.

---

## 1. Circuit Topology & Simulation Setup

The switching circuit consists of a low-side N-channel power MOSFET driving a resistive load from a $300\,\text{V}_{\text{DC}}$ bus, controlled by a $0\text{–}15\,\text{V}$ gate pulse generator through a series gate resistor.

> **Device Note:** While the assignment specification references the `IXFH12N100Q` power MOSFET, the PSpice transient and parametric simulations below were executed using the `IRFPG50` ($1000\,\text{V}$-class N-channel power MOSFET, labeled `M1`), preserving the exact circuit topology, bus voltage, load resistance, gate drive waveform, and simulation profile.

### Circuit Parameters
| Parameter | Symbol | Nominal Value | Description |
| :--- | :---: | :---: | :--- |
| DC Bus Voltage | $V_1$ ($V_{\text{DC}}$) | $300\,\text{V}$ | Main DC supply rail |
| Load Resistance | $R_1$ ($R_L$) | $100\,\Omega$ | Drain resistive load ($I_{D,\text{on}} \approx 3\,\text{A}$) |
| Gate Resistance | $R_2$ ($R_G$) | $15\,\Omega$ | Baseline series gate-drive resistor |
| Power MOSFET | $M_1$ | `IRFPG50` | High-voltage N-channel power MOSFET |
| Gate Pulse Source | $V_2$ | $0\,\text{V} \to 15\,\text{V}$ | $T_D = 1\,\mu\text{s},\; T_R = T_F = 1\,\text{ns},\; PW = 10\,\mu\text{s},\; PER = 20\,\mu\text{s}$ |

### Transient Simulation Profile
* **Analysis Type:** Time Domain (Transient)
* **Maximum Step Size (`TSTEP`):** $2\,\text{ns}$
* **Run To Time (`TSTOP`):** $17\,\mu\text{s}$

![Circuit Schematic and DC Bias Point](images/01_circuit_schematic_dc_bias.png)

In the initial DC bias point ($V_{GS} = 0\,\text{V}$), the MOSFET is in the off-state, blocking the full $300\,\text{V}$ bus voltage with a drain leakage current of $I_D = 67.5\,\mu\text{A}$ and zero steady-state gate current ($I_G = 0\,\text{A}$).

---

## 2. Part 1 — Baseline Switching Waveforms & Extraction of $t_{\text{on}}$ and $t_{\text{off}}$

### 2.1 Full Switching Cycle Overview ($0 \text{ to } 17\,\mu\text{s}$)
With $R_G = 15\,\Omega$, the gate drive transitions high at $t = 1\,\mu\text{s}$ and returns low at $t = 11\,\mu\text{s}$. During the $10\,\mu\text{s}$ on-state interval, $V_{GS}$ settles at $15\,\text{V}$ and $V_{DS}$ drops to its low conduction voltage ($I_D R_{DS(\text{on})}$), clearly exhibiting the characteristic **Miller plateau** on both transitions.

![Full Switching Cycle Waveforms](images/02_part1_full_switching_cycle.png)

---

### 2.2 Turn-On Transient Analysis ($t_{\text{on}}$)
Zooming into the turn-on interval ($0.55\,\mu\text{s} \text{ to } 1.55\,\mu\text{s}$) reveals the classic three-stage MOSFET turn-on sequence:
1. **Turn-On Delay ($t_{d(\text{on})}$):** $C_{iss} = C_{gs} + C_{gd}$ charges through $R_G = 15\,\Omega$ until $V_{GS}$ reaches the threshold voltage ($V_{\text{th}}$).
2. **Miller Plateau & $V_{DS}$ Fall:** Once the channel conducts, $V_{DS}$ drops rapidly from $300\,\text{V}$ toward $0\,\text{V}$ while $V_{GS}$ remains nearly flat at the Miller plateau ($\approx 4.6\text{–}5\,\text{V}$), as gate current primarily discharges $C_{gd}$.
3. **Final Gate Overdrive:** After $V_{DS}$ reaches the ohmic region, $V_{GS}$ resumes charging exponentially toward $15\,\text{V}$.

![Zoomed Turn-On Transient](images/03_part1_turn_on_zoomed.png)

Using PSpice Probe cursors on the turn-on edge:
* **Gate Threshold Onset (`A1`):** $V_{GS}$ crosses $1.75\,\text{V}$ ($\approx 10\%$ of $15\,\text{V}$) at $t = 1.0046\,\mu\text{s}$ ($4.6\,\text{ns}$ after the $1.000\,\mu\text{s}$ drive edge).
* **Drain Fall Onset (`A1`):** $V_{DS}$ begins falling from the $300\,\text{V}$ rail ($300.70\,\text{V}$) at $t = 1.0155\,\mu\text{s}$, corresponding to a turn-on delay of $t_{d(\text{on})} \approx 15.5\,\text{ns}$ from the input pulse edge ($\approx 10.9\,\text{ns}$ from $10\%\,V_{GS}$).
* **Turn-On Completion:** From the zoomed waveform, $V_{DS}$ completes its linear fall down to the $10\%$ level ($30\,\text{V}$) at $t \approx 1.125\text{–}1.135\,\mu\text{s}$, yielding a total turn-on switching time of **$t_{\text{on}} \approx 125\text{–}135\,\text{ns}$**.

| Gate Rise Onset ($1.75\,\text{V}$) | Drain Fall Onset ($300.70\,\text{V}$) |
| :---: | :---: |
| ![Turn-On VGS Cursor](images/04_part1_cursor_turn_on_vgs_start.png) | ![Turn-On VDS Fall Cursor](images/05_part1_cursor_turn_on_vds_fall.png) |

---

### 2.3 Turn-Off Transient Analysis ($t_{\text{off}}$)
At $t = 11.000\,\mu\text{s}$, the gate pulse switches from $15\,\text{V}$ to $0\,\text{V}$, initiating the turn-off sequence:
1. **Turn-Off Delay ($t_{d(\text{off})}$):** $C_{iss}$ discharges from $15\,\text{V}$ down to the Miller plateau ($\approx 4.2\,\text{V}$), during which $V_{DS}$ remains near its on-state value.
2. **Miller Plateau & $V_{DS}$ Rise:** Gate current discharges/charges $C_{gd}$ in the reverse direction while $V_{DS}$ rises toward $300\,\text{V}$ and $I_D$ falls to zero.
3. **Channel Pinch-Off:** Once $V_{DS}$ reaches $300\,\text{V}$, $V_{GS}$ decays exponentially below $V_{\text{th}}$ to $0\,\text{V}$.

Using PSpice Probe cursors on the turn-off edge:
* **Turn-Off Pulse Edge (`A1`):** $t_{\text{start}} = 11.000\,\mu\text{s}$ ($V_{GS}$ begins falling from the $15\,\text{V}$ drive rail).
* **$90\%\,V_{DS}$ Crossing (`A1`):** $V_{DS}$ reaches $270.26\,\text{V}$ ($90\%$ of $300\,\text{V}$) at $t = 11.342\,\mu\text{s}$.

$$t_{\text{off}} = 11.342\,\mu\text{s} - 11.000\,\mu\text{s} = 342\,\text{ns}$$

| Turn-Off Edge Start ($11.000\,\mu\text{s}$) | Turn-Off $90\%\,V_{DS}$ ($11.342\,\mu\text{s}$) |
| :---: | :---: |
| ![Turn-Off Start Cursor](images/06_part1_cursor_turn_off_start.png) | ![Turn-Off 90% VDS Cursor](images/07_part1_cursor_turn_off_90pct.png) |

---

## 3. Part 2 — Effect of Gate Resistance ($R_G \in [1\,\Omega, 30\,\Omega]$) on Switching Times

A parametric sweep of $R_G$ across six discrete values spanning **$1\,\Omega$ to $30\,\Omega$** was performed to observe the impact on both turn-on and turn-off drain-source voltage transitions.

| Turn-On $V_{DS}$ Sweep ($R_G = 1\text{–}30\,\Omega$) | Turn-Off $V_{DS}$ Sweep ($R_G = 1\text{–}30\,\Omega$) |
| :---: | :---: |
| ![RG Sweep Turn-On VDS](images/08_part2_rg_sweep_turn_on_vds.png) | ![RG Sweep Turn-Off VDS](images/09_part2_rg_sweep_turn_off_vds.png) |

### Physical & Circuit Analysis
* **Monotonic Increase in Switching Times:** Increasing $R_G$ directly increases both $t_{\text{on}}$ and $t_{\text{off}}$ almost linearly. At $R_G = 1\,\Omega$ (green trace), the transition is sharpest; at $R_G = 30\,\Omega$ (cyan trace), the transition stretches significantly ($V_{DS}$ turn-on completion shifts to $\approx 1.27\,\mu\text{s}$ and turn-off completion stretches to $\approx 11.8\,\mu\text{s}$).
* **RC Time Constant ($t_{d(\text{on})}, t_{d(\text{off})}$):** The delay intervals are governed by charging and discharging the input capacitance $C_{iss} = C_{gs} + C_{gd}$ through the total gate loop resistance ($R_G + R_{G,\text{int}}$):
  $$\tau_G = (R_G + R_{G,\text{int}}) C_{iss}$$
  Larger $R_G$ reduces the initial gate current $I_G = \frac{V_{GG}}{R_G}$, delaying when $V_{GS}$ crosses $V_{\text{th}}$ (turn-on) or drops to the Miller level (turn-off).
* **Miller Plateau Slew Rate ($dV_{DS}/dt$):** During the voltage transition, $V_{GS}$ is clamped near the Miller plateau $V_{\text{GP}}$, so the gate current available to charge/discharge $C_{gd}$ is fixed at:
  $$I_{G,\text{on}} = \frac{V_{\text{drive}} - V_{\text{GP}}}{R_G}, \qquad I_{G,\text{off}} = \frac{V_{\text{GP}}}{R_G}$$
  Consequently, the drain-source slew rate $\left|\frac{dV_{DS}}{dt}\right| \approx \frac{I_G}{C_{gd}}$ is inversely proportional to $R_G$. Doubling $R_G$ halves the gate current and roughly doubles the voltage rise/fall time.
* **Asymmetry Between Turn-On and Turn-Off:** Notice that turn-off is noticeably slower than turn-on for every $R_G$ value. During turn-on, the driving voltage across $R_G$ is $V_{\text{drive}} - V_{\text{GP}} \approx 15 - 4.8 = 10.2\,\text{V}$, whereas during turn-off only $V_{\text{GP}} \approx 4.2\,\text{V}$ is available to discharge the gate to $0\,\text{V}$, yielding a smaller discharge current and longer Miller plateau.

---

## 4. Part 3 — Power Dissipation & Switching Loss vs. Gate Resistance *(In Progress)*

### 4.1 Instantaneous Turn-Off Power Dissipation ($P_{\text{off}}(t) = V_{DS}(t) \cdot I_D(t)$)
Plotting the instantaneous MOSFET power dissipation across the turn-off transient for $R_G \in [1\,\Omega, 30\,\Omega]$ highlights the direct trade-off between switching speed and switching energy loss.

![Turn-Off Instantaneous Power vs RG](images/10_part3_rg_sweep_turn_off_power.png)

### Key Observations (Turn-Off Loss Evaluation)
1. **Constant Peak Power ($\approx 225\,\text{W}$):** Because the load is purely resistive ($R_L = 100\,\Omega$), the instantaneous power during switching follows $P(t) = V_{DS}(t)\,\frac{V_{\text{DC}} - V_{DS}(t)}{R_L}$, which reaches its theoretical maximum at the midpoint $V_{DS} = V_{\text{DC}}/2 = 150\,\text{V}$:
   $$P_{\text{peak}} = \frac{V_{\text{DC}}^2}{4 R_L} = \frac{300^2}{4 \times 100} = 225\,\text{W}$$
   As confirmed in the simulation, every $R_G$ curve peaks at $\approx 225\,\text{W}$ regardless of gate resistance.
2. **Pulse Width & Switching Energy Growth ($E_{\text{off}}$):** While $P_{\text{peak}}$ remains invariant, increasing $R_G$ from $1\,\Omega$ to $30\,\Omega$ widens the overlap duration between high $V_{DS}$ and high $I_D$ (from $\approx 150\,\text{ns}$ at $1\,\Omega$ to $\approx 650\text{–}700\,\text{ns}$ at $30\,\Omega$). Since switching energy loss is the time integral of instantaneous power:
   $$E_{\text{off}} = \int_{t_{\text{off}}} V_{DS}(t)\,I_D(t)\,dt \approx \frac{1}{6}\,V_{\text{DC}}\,I_{D,\text{on}}\,t_{\text{sw}}$$
   increasing $R_G$ produces a nearly proportional increase in turn-off switching energy loss and average switching power loss ($P_{\text{sw,off}} = E_{\text{off}} \cdot f_{\text{sw}}$).
3. **Conduction Floor:** Prior to $t = 11\,\mu\text{s}$, all curves share the same low steady-state conduction power ($P_{\text{cond}} = I_{D,\text{on}}^2 R_{DS(\text{on})} \approx 9\text{–}10\,\text{W}$), confirming that $R_G$ affects dynamic switching losses rather than static conduction loss.
#### Cumulative Switching & Conduction Energy Loss ($E_{\text{total}}$)

![Cumulative Energy Loss Across R_G Sweep](images/11_part3_rg_sweep_switching_energy.png)

By plotting the running time-integral of instantaneous drain power in PSpice (`s(V(M1:d)*ID(M1))`), the cumulative energy dissipated over a full switching cycle,

$$E(t) = \int_0^t v_{DS}(\tau)\,i_D(\tau)\,d\tau$$

is decomposed into three distinct regions across the 6-step $R_G$ sweep:

1. **Turn-On Energy Step ($t \approx 1\,\mu\text{s}$):** A sharp initial energy jump corresponding to $E_{\text{on}}$, which grows monotonically with increasing $R_G$ due to the slower $V_{DS}$ fall and $I_D$ rise overlap.
2. **Conduction Ramp ($1.2\,\mu\text{s} \le t \le 11\,\mu\text{s}$):** A linear slope corresponding to steady-state conduction loss ($P_{\text{cond}} = I_{D,\text{on}}^2 R_{DS(\text{on})}$). All curves exhibit an identical slope, confirming that gate resistance has no impact on on-state conduction energy.
3. **Turn-Off Energy Step ($t \approx 11\,\mu\text{s}$):** A second, larger energy jump representing $E_{\text{off}}$, pushing the total cycle energy $E_{\text{total}}$ from roughly $\approx 178\,\mu\text{J}$ at the lowest $R_G$ up to $\approx 275\,\mu\text{J}$ at the highest $R_G$ before flattening during the off-state ($t > 12\,\mu\text{s}$).

---

### Part 4: Gate-Drive Parameter Comparison & Switching Power Impact

![Switching Power Comparison Across Gate-Drive Cases](images/12_part4_sweep_switching_power.png)

Evaluating instantaneous power `V(M1:d)*ID(M1)` across three distinct gate-drive conditions highlights how drive strength governs switching energy without altering peak power stress:

- **Constant Peak Power Envelope:** All three traces reach the same theoretical resistive-load peak switching power at the midpoint ($V_{DS} = V_{\text{DC}}/2 = 150\,\text{V}$, $I_D = I_{D,\text{on}}/2 \approx 1.5\,\text{A}$):
  $$P_{\text{peak}} = \frac{V_{\text{DC}}^2}{4 R_1} = \frac{300^2}{4 \times 100} = 225\,\text{W}$$
- **Pulse-Width Modulation of Losses:** Stronger gate drive produces narrow turn-on ($t \approx 1\,\mu\text{s}$) and turn-off ($t \approx 11\,\mu\text{s}$) power pulses, whereas weaker drive noticeably broadens the switching intervals—particularly during turn-off ($11\text{–}12\,\mu\text{s}$)—directly increasing switching energy loss.

#### Individual & Parametric $V_{DS}$ / $V_{GS}$ Switching Comparisons

| Operating Condition / Sweep | Full-Cycle / Zoomed Waveform |
| :--- | :---: |
| **Case 1 ($0\text{–}18\,\mu\text{s}$, 400 V scale)** | ![Case 1 Full Cycle](images/13_part4_case1_vds_vgs_full_cycle.png) |
| **Case 2 ($0\text{–}18\,\mu\text{s}$, 400 V scale)** | ![Case 2 Full Cycle](images/14_part4_case2_vds_vgs_full_cycle.png) |
| **4-Step Parametric Sweep ($0\text{–}14.96\,\mu\text{s}$)** | ![Parametric Sweep Vds Vgs](images/15_part4_param_sweep_vds_vgs.png) |

Zoomed single-pulse captures ($0.50\,\mu\text{s} \text{ to } 12.00\,\mu\text{s}$ on a $0\text{–}300\,\text{V}$ scale) further isolate the turn-on ($1\,\mu\text{s}$) and turn-off ($11\,\mu\text{s}$) edge transitions across the tested configurations:

| Test Configuration | Zoomed Switching Window ($0.50\text{–}12.00\,\mu\text{s}$) |
| :--- | :---: |
| **Test 1** | ![Test 1 Zoomed](images/16_part5_test1_vds_vgs_zoomed.png) |
| **Test 2** | ![Test 2 Zoomed](images/17_part5_test2_vds_vgs_zoomed.png) |
| **Test 3** | ![Test 3 Zoomed](images/18_part5_test3_vds_vgs_zoomed.png) |

---

### Part 5: Asymmetric Gate-Drive Network (Independent Turn-On & Turn-Off Control)

![Asymmetric Gate-Drive Schematic](images/19_asymmetric_gate_drive_schematic.png)

To decouple turn-on and turn-off switching speeds, an asymmetric diode-assisted gate-drive network is implemented around the `IRFPG50` (`M1`) gate:

- **Circuit Modification:** Resistor $R_2 = 45\,\Omega$ is placed in parallel with a series branch consisting of fast-switching diode `D1` (`D1N4148`, anode connected to pulse source `V2`) and resistor $R_3 = 22.5\,\Omega$.
- **Gate Drive Excitation:** `V2` (`VPULSE`) switches between $0\,\text{V}$ and $15\,\text{V}$ with $t_r = t_f = 1\,\text{ns}$, $T_D = 1\,\mu\text{s}$, $PW = 10\,\mu\text{s}$, and $PER = 20\,\mu\text{s}$ ($f_{\text{sw}} = 50\,\text{kHz}$), feeding a $300\,\text{V}$ DC bus and $R_1 = 100\,\Omega$ drain load (DC bias leakage $67.5\,\mu\text{A}$).

#### Operating Principle

1. **Turn-On Path (`D1` Forward-Biased):** When `V2` steps from $0\,\text{V}$ to $+15\,\text{V}$, `D1` conducts, placing $R_2$ and $R_3$ in parallel:
   $$R_{G,\text{on}} \approx R_2 \parallel R_3 = \frac{45 \times 22.5}{45 + 22.5} = 15\,\Omega$$
   The lower effective resistance delivers higher peak charging current to $C_{iss}$, accelerating turn-on and reducing $E_{\text{on}}$.
2. **Turn-Off Path (`D1` Reverse-Biased):** When `V2` returns to $0\,\text{V}$ while $V_{GS} \approx 15\,\text{V}$, `D1` blocks reverse discharge current, forcing the gate capacitance to discharge solely through $R_2$:
   $$R_{G,\text{off}} = R_2 = 45\,\Omega$$
   This provides a controlled, slower $dV_{DS}/dt$ during turn-off to mitigate voltage overshoot and EMI while maintaining fast turn-on.

#### Resulting Switching Waveforms

![Asymmetric Gate-Drive Switching Waveforms](images/20_asymmetric_gate_drive_vds_vgs.png)

The simulated $V_{DS}$ (`V(M1:d)`) and $V_{GS}$ (`V(M1:g)`) waveforms ($0.50\,\mu\text{s}$ to $13.00\,\mu\text{s}$) confirm proper asymmetric operation:
- **Fast Turn-On ($t \approx 1.0\text{–}1.3\,\mu\text{s}$):** Driven through $R_{G,\text{on}} = 15\,\Omega$, $V_{DS}$ falls rapidly from $300\,\text{V}$ to $V_{DS(\text{on})}$ as $V_{GS}$ charges up to $15\,\text{V}$.
- **Controlled Turn-Off ($t \approx 11.0\text{–}11.45\,\mu\text{s}$):** Discharging through $R_{G,\text{off}} = 45\,\Omega$, $V_{DS}$ rises smoothly back to $300\,\text{V}$ without excessive ringing.

---

### Summary & Key Takeaways

- **Gate Resistance Trade-off:** Increasing $R_G$ slows down both $dV_{DS}/dt$ and $dI_D/dt$, widening the $V_{DS}$–$I_D$ overlap interval and proportionally raising $E_{\text{on}}$, $E_{\text{off}}$, and total switching losses, while leaving steady-state conduction loss ($P_{\text{cond}}$) unchanged.
- **Asymmetric Gate Drive Advantage:** Adding an anti-parallel diode–resistor path (`D1N4148` + $R_3$) enables independent tuning of $R_{G,\text{on}}$ ($15\,\Omega$) and $R_{G,\text{off}}$ ($45\,\Omega$), balancing switching speed, energy efficiency, and overshoot suppression.
