# Active-Load NMOS Differential Pair

Design, hand analysis, and PSpice simulation of an **NMOS differential pair with a PMOS current-mirror active load**. This project covers theoretical sizing and small-signal modeling, DC operating point verification, large-signal voltage transfer characteristics (VTC), small-signal transient gain, and input common-mode range (ICMR) evaluation.

---

## 1. Theoretical Analysis & Hand Calculations

### Technology Parameters
The hand calculations are based on the following nominal MOSFET technology parameters:

| Parameter | NMOS ($M_1, M_2$) | PMOS ($M_3, M_4$) |
| :--- | :---: | :---: |
| $\mu C_{ox}$ | $200\,\mu\text{A/V}^2$ | $100\,\mu\text{A/V}^2$ |
| $V_{th}$ | $+0.5\,\text{V}$ | $-0.5\,\text{V}$ |
| $\lambda$ | $0.1\,\text{V}^{-1}$ | $0.2\,\text{V}^{-1}$ |

With a tail current of $I_{SS} = 200\,\mu\text{A}$, each branch carries a quiescent drain current of:

$$I_{D1} = I_{D2} = I_{D3} = I_{D4} = \frac{I_{SS}}{2} = 100\,\mu\text{A}$$

### Transistor Sizing ($W/L$)
Targeting an overdrive voltage of $V_{OV} = |V_{GS} - V_{th}| = 0.2\,\text{V}$ for all transistors (neglecting channel-length modulation initially):

$$I_D = \frac{1}{2}\mu C_{ox}\left(\frac{W}{L}\right)V_{OV}^2$$

- **NMOS Differential Pair ($M_1, M_2$):**
  $$\left(\frac{W}{L}\right)_{1,2} = \frac{2 I_D}{\mu_n C_{ox} V_{OV}^2} = \frac{2 \times 100\,\mu\text{A}}{200\,\mu\text{A/V}^2 \times (0.2\,\text{V})^2} = 25$$

- **PMOS Active Load ($M_3, M_4$):**
  $$\left(\frac{W}{L}\right)_{3,4} = \frac{2 I_D}{\mu_p C_{ox} V_{OV}^2} = \frac{2 \times 100\,\mu\text{A}}{100\,\mu\text{A/V}^2 \times (0.2\,\text{V})^2} = 50$$

### Small-Signal Parameters & Theoretical Voltage Gain
- **Transconductance ($g_{m1,2}$):**
  $$g_{m1,2} = \frac{2 I_D}{V_{OV}} = \frac{2 \times 100\,\mu\text{A}}{0.2\,\text{V}} = 1\,\text{mS}$$

- **Output Resistances ($r_{o1,2}, r_{o3,4}$):**
  $$r_{o1} = r_{o2} = \frac{1}{\lambda_n I_D} = \frac{1}{0.1\,\text{V}^{-1} \times 100\,\mu\text{A}} = 100\,\text{k}\Omega$$
  $$r_{o3} = r_{o4} = \frac{1}{\lambda_p I_D} = \frac{1}{0.2\,\text{V}^{-1} \times 100\,\mu\text{A}} = 50\,\text{k}\Omega$$

- **Differential-to-Single-Ended DC Gain ($A_v$):**
  Applying KCL at the single-ended output node ($V_{out} = V_{D2} = V_{D4}$), the current mirror reflects the $-\Delta i$ signal from $M_1$ through $M_3$–$M_4$ as $+\Delta i$ into the output node, summing with the $+\Delta i$ change from $M_2$ to yield a total signal current of $2\Delta i = g_{m1,2} v_{id}$:
  $$A_v = g_{m1,2}\,(r_{o2} \parallel r_{o4}) = 1\,\text{mS} \times (100\,\text{k}\Omega \parallel 50\,\text{k}\Omega) = 33.33\,\text{V/V} \approx 30.46\,\text{dB}$$

---

## 2. DC Bias Point & Initial Verification

The circuit was first verified with $V_{DD} = 10\,\text{V}$, $I_{SS} = 200\,\mu\text{A}$, and $V_{CM} = 1.5\,\text{V}$ (using custom `MyNMOS` and `MyPMOS` models with bulk terminals tied to their respective sources to eliminate body effect), and then operated at $V_{DD} = 5\,\text{V}$ for the remaining analyses.

| Node / Quantity | $V_{DD} = 10\,\text{V}$ | $V_{DD} = 5\,\text{V}$ |
| :--- | :---: | :---: |
| Gate Common-Mode Voltage ($V_{CM}$) | $1.50\,\text{V}$ | $1.50\,\text{V}$ |
| Tail Source Node ($V_S$) | $445\,\text{mV}$ | $415\,\text{mV}$ |
| Output / Mirror Node ($V_{out}$) | $8.52\,\text{V}$ | $3.52\,\text{V}$ |
| Branch Drain Currents ($I_{D1}, I_{D2}$) | $100\,\mu\text{A}$ | $100\,\mu\text{A}$ |

- **Saturation Check ($V_{DD} = 5\,\text{V}$):**
  - **$M_1, M_2$ (NMOS):** $V_{GS} = 1.085\,\text{V}$, $V_{DS} = 3.105\,\text{V} \ge V_{GS} - V_{thn} = 0.585\,\text{V}$ (Saturation confirmed).
  - **$M_3, M_4$ (PMOS):** $|V_{GS}| = |V_{DS}| = 1.48\,\text{V} \ge |V_{GS} - V_{thp}| = 0.98\,\text{V}$ (Saturation confirmed).

![DC Bias Point and Initial Transient Test](./images/01-bias-point-transient-10v.png)

---

## 3. Large-Signal Analysis & VTC (DC Sweep)

To extract the Voltage Transfer Characteristic (VTC), the differential input was parameterized as $V_{in1} = V_{CM} + V_{id}/2$ and $V_{in2} = V_{CM} - V_{id}/2$ (with $V_{DD} = 5\,\text{V}$, $V_{CM} = 1.5\,\text{V}$), and $V_{id}$ was swept from $-100\,\text{mV}$ to $+100\,\text{mV}$ in $1\,\text{mV}$ steps.

![DC Sweep Schematic Setup](./images/02-dc-sweep-schematic.png)

![VTC and Derivative Gain Curve](./images/03-vtc-and-gain-curve.png)

### Observations
- **Output Voltage Swing:** The single-ended output $V_{out}$ transitions smoothly from approximately $4.65\,\text{V}$ (when $M_2$ is cut off / $M_4$ enters deep triode) down to $0.68\,\text{V}$ (when $M_2$ enters triode near $V_S + V_{DS,sat}$).
- **Linear Region & Large-Signal Gain:** The linear transition occurs roughly within $V_{id} \in [-15\,\text{mV}, +40\,\text{mV}]$. Taking the derivative $dV_{out}/dV_{id}$ yields a peak large-signal voltage gain magnitude of approximately $|A_v| \approx 62\,\text{V/V}$ across the active region.

---

## 4. Small-Signal Transient Analysis

Two out-of-phase sinusoidal signals ($f = 1\,\text{kHz}$, $V_{\text{ampl}} = 2.5\,\text{mV}$ per input $\implies V_{id,p-p} = 10\,\text{mV}$, DC offset $V_{CM} = 1.5\,\text{V}$) were applied to verify linear amplification without distortion.

![Transient Small-Signal Gain](./images/04-transient-small-signal-gain.png)

### Results
- The output waveform oscillates cleanly around the DC operating point ($3.52\,\text{V}$) with an inverted phase relative to the differential input $V(V_2^+) - V(V_3^+)$.
- The measured peak-to-peak output swing confirms the small-signal voltage gain ($A_v = V_{out,p-p} / V_{id,p-p}$) observed in the VTC slope.

---

## 5. Input Common-Mode Range (ICMR) & Unity-Gain Tracking

The input common-mode voltage $V_{CM}$ was swept from $0\,\text{V}$ to $V_{DD} = 5\,\text{V}$ in two configurations:

1. **Open-Loop Differential Common-Mode Sweep:** With both gates tied to $V_{CM}$ and an ideal DC tail current source ($I_{SS} = 200\,\mu\text{A}$), the output node remains steady at $3.52\,\text{V}$ across the sweep due to the symmetry of the differential pair and ideal tail current rejection.

![Open-Loop Common-Mode Sweep](./images/05-icmr-differential-sweep.png)

2. **Unity-Gain Buffer Configuration:** Connecting the output node ($M_2$ drain) directly back to the $M_2$ gate tests the practical linear tracking range (ICMR) of the amplifier.

![Unity-Gain Common-Mode Tracking](./images/06-unity-gain-cm-tracking.png)

### Observations
- $V_{out}$ tracks $V_{CM}$ linearly from $0\,\text{V}$ up to approximately $4.3\,\text{V}$, above which $M_4$ is pushed out of saturation (triode region) and the output saturates near $\sim 4.45\,\text{V}$.
- Outside the valid ICMR:
  - **Too high $V_{CM}$ ($V_{CM} > V_{DD} - |V_{GS3}| + V_{thn}$):** $M_1$ and $M_2$ enter the triode region (or $M_4$ enters triode in unity-gain mode).
  - **Too low $V_{CM}$ (with a practical MOSFET tail source instead of an ideal $I_{SS}$):** The tail current transistor enters the triode/cutoff region once $V_{CM} < V_{GS1,2} + V_{DS,sat(tail)}$.
