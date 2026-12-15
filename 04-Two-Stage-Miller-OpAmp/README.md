# Two-Stage Feedback Amplifier with Differential Input

Design, biasing, frequency-response characterization, and harmonic distortion (THD) analysis of a **two-stage MOS amplifier with a BJT current-mirror biasing network and negative feedback**, simulated in **PSpice**.

---

## Circuit Architecture

The amplifier consists of three main blocks:

1. **Biasing Network ($Q_1\text{–}Q_3$, `Q2N2222`):**
   - A $200\,\mu\text{A}$ reference current source ($I_1$) feeds diode-connected BJT $Q_1$ with emitter degeneration $R_5$.
   - $Q_2$ mirrors and scales the reference current to provide the differential-pair tail current ($I_{\text{tail}} \approx 1.91\,\text{mA}$).
   - $Q_3$ serves as the active current-sink load for the second stage ($I_{C3} \le 2\,\text{mA}$).

2. **First Stage — Differential Input Pair ($M_1, M_2$, `MbreakN`):**
   - NMOS differential pair biased at $V_{CM} = 5\,\text{V}$ with resistive drain loads $R_1 = R_2$.
   - Source degeneration resistors $R_3 = R_4 = 100\,\Omega$ bypassed by $C_2 = C_3 = 10\,\mu\text{F}$ to stabilize the DC bias while preserving high midband AC gain.

3. **Second Stage — Common-Source Gain Stage ($M_3$, `MbreakP`):**
   - PMOS common-source amplifier driven by the drain of $M_2$, loaded by $Q_3$.
   - Miller compensation capacitor $C_1 = 2\,\text{pF}$ connected between the gate and drain of $M_3$ for dominant-pole frequency compensation and stability.

### Initial Reference Schematic

![Initial Reference Schematic](./images/01-initial-schematic.png)

---

## Design Specifications & Results

| Parameter | Target / Requirement | Simulated Result |
| :--- | :---: | :---: |
| Supply Voltage ($V_{CC}$) | $15\,\text{V}$ | $15\,\text{V}$ |
| Input Common-Mode Bias ($V_{\text{bias}}$) | $5\,\text{V}$ | $5.00\,\text{V}$ |
| Differential Branch Current ($I_{D1}, I_{D2}$) | $0.5\,\text{mA} \times (\text{ID} \bmod 3)$ | $955\,\mu\text{A}$ per branch ($I_{\text{tail}} = 1.91\,\text{mA}$) |
| Second-Stage Current ($I_{D3} / I_{C3}$) | $\le 2\,\text{mA}$ | $1.26\,\text{mA}$ (open-loop) / $1.87\,\text{mA}$ (closed-loop) |
| Midband Voltage Gain ($A_v$) | $\ge 200\,\text{V/V}$ ($\ge 46\,\text{dB}$) | $\approx 560\,\text{V/V}$ ($\approx 55\,\text{dB}$) |
| Output THD ($V_{\text{in}} = 5\,\text{mV},\; f = 1\,\text{kHz}$) | Measure $V_1, V_2, V_3$ & THD | $0.4725\%$ (PSpice 9-harmonic) / $0.358\%$ ($V_2, V_3$ only) |

---

## Step-by-Step Analysis & Simulations

### 1. DC Biasing & Current Mirror Tuning (Part b)
To establish the required branch currents and center the output DC operating point near mid-rail:
- The current-mirror emitter resistors were tuned to $R_5 = R_6 = R_7 = 100\,\Omega$ (with $R_8 = 10\,\text{k}\Omega$ at the base of $Q_3$ in the open-loop configuration), yielding:
  - $I_{D1} = I_{D2} = 955\,\mu\text{A}$ ($I_{\text{tail}} = 1.91\,\text{mA}$)
  - $I_{C3} = 1.26\,\text{mA} \le 2\,\text{mA}$
  - $V_{D1} = V_{D2} = 13.3\,\text{V}$, $V_{S1} = V_{S2} = 3.60\,\text{V}$, and $V_{\text{out,DC}} = 7.54\,\text{V}$.
- Drain load resistors were set to $R_1 = R_2 = 1.742\,\text{k}\Omega$.

![DC Bias Operating Point](./images/02-dc-bias-operating-point.png)

---

### 2. AC Frequency Response & Bandwidth (Part c)
An AC sweep from $1\,\text{Hz}$ to $100\,\text{MHz}$ was performed at the output node to verify both the midband gain and the lower/upper cutoff characteristics:
- **Midband Gain:** Peaks at approximately $560\,\text{V/V}$ ($\sim 55\,\text{dB}$), exceeding the $200\,\text{V/V}$ design target.
- **Lower Cutoff Region ($f_L$):** Determined by the source-degeneration bypass network ($R_3, R_4 = 100\,\Omega$ in parallel with $C_2, C_3 = 10\,\mu\text{F}$), transitioning from the low-frequency degenerated gain ($\sim 390\,\text{V/V}$) into the full midband plateau above $\sim 200\text{–}300\,\text{Hz}$.
- **Upper Cutoff Frequency ($f_H$):** Set around $\sim 30\text{–}40\,\text{kHz}$ due to the Miller-multiplied compensation capacitance ($C_1 = 2\,\text{pF}$).

![AC Frequency Response](./images/03-ac-frequency-response.png)

---

### 3. Closed-Loop Transient Response ($5\,\text{mV}$ Input at $1\,\text{kHz}$)
The amplifier was configured in a **unity-gain negative-feedback** topology by connecting the output ($V_{\text{out}}$) back to the gate of $M_1$ while driving the gate of $M_2$ with a $1\,\text{kHz}$ sinusoid ($V_{\text{off}} = 5\,\text{V}$, $V_{\text{ampl}} = 5\,\text{mV}$), with $R_1 = R_2 = 1.88\,\text{k}\Omega$ and $R_5 = 1.4\,\text{k}\Omega$.

- The transient waveform over $0\text{–}20\,\text{ms}$ exhibits a clean sinusoidal output centered at $V_{\text{out,DC}} \approx 5.256\,\text{V}$ with a $\approx 5\,\text{mV}$ peak amplitude, confirming accurate closed-loop tracking.

![Transient 5mV Output](./images/04-transient-5mv-output.png)

---

### 4. Fourier Analysis & Total Harmonic Distortion (Part d)
PSpice Fourier analysis was performed on the transient output voltage `V(N02400)` at $f_0 = 1\,\text{kHz}$:

- **DC Component:** $5.25555\,\text{V}$

| Harmonic | Frequency | Amplitude ($V_n$) | Normalized ($V_n / V_1$) | Phase (deg) |
| :---: | :---: | :---: | :---: | :---: |
| **1st ($V_1$)** | $1.000\,\text{kHz}$ | $5.025\,\text{mV}$ | $1.000$ | $0.463^\circ$ |
| **2nd ($V_2$)** | $2.000\,\text{kHz}$ | $6.470\,\mu\text{V}$ | $1.288 \times 10^{-3}$ | $-99.26^\circ$ |
| **3rd ($V_3$)** | $3.000\,\text{kHz}$ | $16.78\,\mu\text{V}$ | $3.339 \times 10^{-3}$ | $-153.3^\circ$ |
| **4th ($V_4$)** | $4.000\,\text{kHz}$ | $5.793\,\mu\text{V}$ | $1.153 \times 10^{-3}$ | $88.46^\circ$ |
| **5th ($V_5$)** | $5.000\,\text{kHz}$ | $10.10\,\mu\text{V}$ | $2.011 \times 10^{-3}$ | $11.92^\circ$ |

#### THD Calculation
Using the first three harmonics ($V_1, V_2, V_3$):

$$\text{THD}_{2,3} = \frac{\sqrt{V_2^2 + V_3^2}}{V_1} = \frac{\sqrt{(6.470\,\mu\text{V})^2 + (16.78\,\mu\text{V})^2}}{5.025\,\text{mV}} \approx 0.358\%$$

Including all harmonics up to the 9th order as reported by PSpice:

$$\text{THD}_{\text{PSpice}} = 0.4725\%$$

![PSpice Fourier and THD Output](./images/05-fourier-thd-analysis.png)

---

### 5. Closed-Loop AC Response
With the source degeneration network removed (sources of $M_1, M_2$ tied directly to $Q_2$ at $3.60\,\text{V}$, giving balanced $I_{D1} = I_{D2} = 938\,\mu\text{A}$ and $I_{C3} = 1.91\,\text{mA}$), the closed-loop AC response across $C_1$ remains flat at $\approx -46\,\text{dB}$ up to $\sim 100\,\text{kHz}$ before rising at higher frequencies due to high-frequency feedthrough through the compensation path.

![Closed-Loop AC Response](./images/06-closed-loop-ac-response.png)
