# CMOS and SPICE — Day 04
## Static Behaviour and Noise Margin Analysis of CMOS Inverter

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130  
**Technology:** SkyWater SKY130 PDK  
**Simulator:** NGSpice  
**Analysis:** DC Sweep and Voltage Transfer Characteristics (VTC)

---

## 1. Introduction

Day 04 focuses on understanding the static behaviour of a CMOS inverter and its ability to tolerate unwanted voltage disturbances.

The study covers Voltage Transfer Characteristics (VTC), logic voltage levels, unity-gain points, noise margins, and the influence of transistor sizing on inverter switching behaviour.

A practical DC sweep analysis is also performed using NGSpice and the SKY130 PDK.

## 2. Learning Objectives

- Understand ideal and practical CMOS inverter characteristics.
- Identify \(V_{IL}\), \(V_{IH}\), \(V_{OL}\), and \(V_{OH}\).
- Understand unity-gain points on the VTC curve.
- Calculate Noise Margin High (NMH) and Noise Margin Low (NML).
- Analyse the undefined input voltage region.
- Study the effect of PMOS-to-NMOS sizing on switching threshold and noise margins.
- Perform DC sweep analysis using NGSpice and SKY130.

## 3. Static Behaviour of CMOS Inverter

### 3.1 Ideal and Practical Voltage Transfer Characteristics

An ideal CMOS inverter exhibits an instantaneous transition between logic HIGH and logic LOW.

For an ideal symmetric inverter, the switching threshold is:

$$
\boxed{V_M = \frac{V_{DD}}{2}}
$$

In a practical CMOS inverter, the transition occurs over a finite input voltage range due to the non-ideal characteristics of MOS transistors.

The Voltage Transfer Characteristic represents the relationship between input and output voltage:

$$
V_{out} = f(V_{in})
$$

### 3.2 Logic Voltage Parameters

Four important voltage parameters define the valid logic levels of a CMOS inverter.

| Parameter | Description |
|---|---|
| \(V_{IL}\) | Maximum input voltage recognised as logic LOW |
| \(V_{IH}\) | Minimum input voltage recognised as logic HIGH |
| \(V_{OL}\) | Maximum output voltage recognised as logic LOW |
| \(V_{OH}\) | Minimum output voltage recognised as logic HIGH |

The input voltage regions are:

$$
\begin{aligned}
V_{in} &\leq V_{IL} &&\Rightarrow \text{Logic LOW} \\[6pt]
V_{IL} &< V_{in} < V_{IH} &&\Rightarrow \text{Undefined Region} \\[6pt]
V_{in} &\geq V_{IH} &&\Rightarrow \text{Logic HIGH}
\end{aligned}
$$

The undefined region is not guaranteed to be interpreted correctly as either logic LOW or logic HIGH.

## 4. VTC Slope and Unity-Gain Points

The slope of the Voltage Transfer Characteristic is expressed as:

$$
\boxed{
\text{Slope} = \frac{dV_{out}}{dV_{in}}
}
$$

For a CMOS inverter, the slope is negative because the output voltage decreases as the input voltage increases.

The two important points on the practical VTC are identified where the slope is approximately \(-1\).

$$
\boxed{
\frac{dV_{out}}{dV_{in}} = -1
}
$$

These are known as unity-gain points.

- The lower-input unity-gain point identifies \(V_{IL}\).
- The higher-input unity-gain point identifies \(V_{IH}\).

These points define the boundaries of the guaranteed input logic regions.

## 5. Noise Margin Analysis

Noise margin represents the maximum voltage disturbance that a digital signal can tolerate while maintaining its correct logic interpretation.

### 5.1 Noise Margin High (NMH)

Noise Margin High represents the noise tolerance of a logic HIGH signal.

$$
\boxed{
NM_H = V_{OH} - V_{IH}
}
$$

### 5.2 Noise Margin Low (NML)

Noise Margin Low represents the noise tolerance of a logic LOW signal.

$$
\boxed{
NM_L = V_{IL} - V_{OL}
}
$$

A larger noise margin indicates better tolerance against unwanted voltage disturbances.

### 5.3 Noise Disturbance Behaviour

- Noise within the available LOW noise margin can be tolerated without changing the LOW logic interpretation.
- Noise within the available HIGH noise margin can be tolerated without changing the HIGH logic interpretation.
- A signal entering the undefined region may not be reliably interpreted.
- Exceeding the available noise margin can cause incorrect logic interpretation.

## 6. Effect of Transistor Sizing on Switching Threshold

The PMOS-to-NMOS sizing ratio influences the switching threshold voltage \(V_M\) and noise margins of a CMOS inverter.

For transistors with different channel lengths, the effective sizing ratio can be expressed as:

$$
\boxed{
\text{Sizing Ratio}
=
\frac{W_p/L_p}{W_n/L_n}
}
$$

Where:

- \(W_p\) and \(L_p\) represent the PMOS width and channel length.
- \(W_n\) and \(L_n\) represent the NMOS width and channel length.

Increasing PMOS width relative to NMOS width strengthens the pull-up network and generally shifts the switching threshold towards a higher input voltage.

### Theoretical Sizing Comparison

The following values represent a theoretical comparison using TSMC 0.25 µm technology.

| PMOS/NMOS Ratio | NMH (V) | NML (V) | \(V_M\) (V) |
|---|---:|---:|---:|
| 1× | 0.30 | 0.30 | 0.99 |
| 2× | 0.35 | 0.30 | 1.20 |
| 3× | 0.40 | 0.30 | 1.25 |
| 4× | 0.42 | 0.27 | 1.30 |
| 5× | 0.42 | 0.27 | 1.44 |

**Observations:**

- Increasing PMOS sizing shifts the switching threshold towards a higher voltage.
- NMH generally increases in the given theoretical comparison.
- NML changes with the transistor sizing ratio.
- Transistor sizing affects the VTC and the available noise margins.

*Note: These are theoretical values from a TSMC 0.25 µm example, not measurements from the SKY130 practical experiment.*

## 7. Practical Experiment — CMOS Inverter DC Analysis Using SKY130

### 7.1 Simulation Environment

| Parameter | Configuration |
|---|---|
| Technology | SKY130 |
| Simulator | NGSpice |
| Process Corner | TT |
| Supply Voltage | 1.8 V |
| PMOS Model | pfet_01v8 |
| NMOS Model | nfet_01v8 |
| PMOS Width | 1 µm |
| NMOS Width | 0.36 µm |
| Channel Length | 0.15 µm |
| Load Capacitance | 50 fF |
| Analysis | DC Sweep |
| Input Sweep | 0 V to 1.8 V |
| Sweep Step | 0.01 V |

### 7.2 Working Directory and Setup

Navigate to the circuit design workspace:

```bash
cd ~/sky130CircuitDesignWorkshop
cd design
ls
```

### 7.3 DC Sweep Configuration

The input voltage is swept from 0 V to 1.8 V with a step size of 0.01 V.

```spice
.dc Vin 0 1.8 0.01
```

### 7.4 CMOS Inverter Netlist

The SPICE netlist contains the PMOS and NMOS transistor models, supply voltage, input voltage source, and load capacitance.

### 7.5 Running the Simulation

Open the netlist using NGSpice:

```bash
ngspice day4_inv_noise_margin_wp1_wn036.spice
```

Run the DC analysis and plot the VTC:

```spice
run
plot v(out) vs v(in)
```

The simulation produces the Voltage Transfer Characteristic of the CMOS inverter.

## 8. Simulation Results — Voltage Transfer Characteristic

The VTC illustrates the relationship between the input and output voltages.

**Simulation Result: VTC Plot**

<img width="1917" height="1198" alt="CMOS Inverter VTC Plot" src="https://github.com/user-attachments/assets/f900a440-5ee9-475a-a04b-d473de27c0ef" />

### Observations

- At a LOW input voltage, the output remains HIGH.
- As the input voltage increases, the output voltage decreases.
- The transition occurs approximately around 0.85–0.90 V.
- At a HIGH input voltage, the output approaches LOW.

The plot demonstrates the inverter's switching behaviour under the selected SKY130 simulation conditions.

## 9. VTC Cursor Measurements

Cursor measurements were captured from the simulated VTC to examine two points in the transition region.

| Measurement | Input Voltage (V) | Output Voltage (V) |
|---|---:|---:|
| Point 1 | 0.742553 | 1.74545 |
| Point 2 | 0.989362 | 0.0927273 |

**Simulation Result: Cursor Measurements**

<img width="1915" height="1056" alt="CMOS Inverter VTC Cursor Measurements" src="https://github.com/user-attachments/assets/09b10ea5-6af0-4c88-8b07-9ca9153dc377" />

**Important:** These values are recorded cursor coordinates, not independently verified \(V_{IL}\) and \(V_{IH}\) values. The derivative of the VTC must be checked to confirm the unity-gain condition before identifying the actual noise-margin voltage limits.

## 10. Key Learnings

- Understood ideal and practical CMOS inverter characteristics.
- Studied Voltage Transfer Characteristics.
- Learned the significance of \(V_{IL}\), \(V_{IH}\), \(V_{OL}\), and \(V_{OH}\).
- Understood unity-gain points and the slope condition of \(-1\).
- Learned Noise Margin High and Noise Margin Low calculations.
- Analysed the undefined input voltage region.
- Studied the influence of transistor sizing on switching threshold and noise margins.
- Performed DC sweep analysis using NGSpice and the SKY130 PDK.
- Captured and examined VTC cursor measurements.

## 11. Conclusion

Day 04 provided an understanding of the static behaviour and noise tolerance of CMOS inverters.

The theoretical study covered voltage transfer characteristics, logic voltage limits, unity-gain points, noise margins, and transistor sizing effects.

The practical experiment using NGSpice and the SKY130 PDK demonstrated how to obtain the inverter VTC and examine its switching behaviour.

These concepts are essential for understanding reliable logic-level communication and noise tolerance in digital circuit design.

---

**Tools and Technologies:** NGSpice | SKY130 PDK | CMOS Inverter | SPICE Simulation | DC Analysis | VTC | Noise Margin Analysis
