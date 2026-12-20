# CMOS and SPICE — Day 04
## Static Behaviour and Noise Margin Analysis of CMOS Inverter

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130  
**Technology:** SkyWater SKY130 PDK  
**Simulator:** NGSpice  
**Analysis:** DC Sweep and Voltage Transfer Characteristics (VTC)

---

## 1. Introduction

Day 04 focuses on the **static behaviour of a CMOS inverter** and the analysis of its Voltage Transfer Characteristics (VTC).

The session explores logic voltage levels, switching behaviour, unity-gain points, noise margins, and the effect of transistor sizing on inverter characteristics.

The practical experiment uses the SKY130 PDK and NGSpice to obtain the DC response of a CMOS inverter.

## 2. Learning Objectives

- Understand the static behaviour of a CMOS inverter.
- Analyse the Voltage Transfer Characteristics (VTC).
- Identify the input and output logic voltage levels.
- Understand unity-gain points and their significance.
- Calculate HIGH and LOW noise margins.
- Study the effect of PMOS-to-NMOS sizing ratio on inverter behaviour.
- Perform DC sweep analysis using NGSpice.

## 3. Static Behaviour of CMOS Inverter

The Voltage Transfer Characteristic describes the relationship between the input and output voltages of a CMOS inverter.

$$
V_{out}=f(V_{in})
$$

For an ideal symmetric CMOS inverter, the switching threshold is:

$$
V_M=\frac{V_{DD}}{2}
$$

At the switching threshold, the input and output voltages are equal.

The inverter operates in three regions:

- **LOW input:** NMOS is OFF and PMOS is ON. The output is HIGH.
- **Transition region:** Both transistors conduct, causing the output voltage to change rapidly.
- **HIGH input:** NMOS is ON and PMOS is OFF. The output is LOW.

## 4. Logic Voltage Levels

The four important voltage parameters used to describe CMOS logic levels are:

| Parameter | Description |
|---|---|
| \(V_{IL}\) | Maximum input voltage recognised as LOW |
| \(V_{IH}\) | Minimum input voltage recognised as HIGH |
| \(V_{OL}\) | Maximum output voltage recognised as LOW |
| \(V_{OH}\) | Minimum output voltage recognised as HIGH |

The input voltage regions are:

**Logic LOW**

$$
V_{in}\leq V_{IL}
$$

**Undefined Region**

$$
V_{IL}<V_{in}<V_{IH}
$$

**Logic HIGH**

$$
V_{in}\geq V_{IH}
$$

The undefined region is the transition range in which the input cannot be guaranteed to represent a valid LOW or HIGH logic level.

## 5. Unity-Gain Points

The slope of the inverter VTC is expressed as:

$$
\frac{dV_{out}}{dV_{in}}
$$

The two unity-gain points occur where the magnitude of the slope equals one:

$$
\frac{dV_{out}}{dV_{in}}=-1
$$

- The lower input-voltage intersection defines \(V_{IL}\).
- The higher input-voltage intersection defines \(V_{IH}\).

These points are important for determining the valid input logic ranges and calculating noise margins.

## 6. Noise Margin Analysis

Noise margin represents the maximum unwanted voltage disturbance that a digital signal can tolerate without causing an incorrect logic interpretation.

**HIGH Noise Margin**

$$
NM_H=V_{OH}-V_{IH}
$$

**LOW Noise Margin**

$$
NM_L=V_{IL}-V_{OL}
$$

A larger noise margin indicates better tolerance to noise in the corresponding logic state.

## 7. Effect of Transistor Sizing

The switching behaviour of a CMOS inverter depends on the relative strengths of its PMOS and NMOS transistors.

The effective transistor sizing ratio is:

$$
\text{Sizing Ratio}
=
\frac{W_p/L_p}{W_n/L_n}
$$

Where:

- \(W_p\), \(L_p\): PMOS width and channel length.
- \(W_n\), \(L_n\): NMOS width and channel length.

Increasing the PMOS width relative to the NMOS width strengthens the pull-up network. This generally shifts the inverter switching threshold towards a higher input voltage.

### Theoretical Comparison

The following table illustrates the effect of changing transistor sizing ratios on noise margins and switching threshold.

**Reference:** Theoretical example using a TSMC 0.25 µm technology. These values are not measured SKY130 simulation results.

| Sizing Ratio | NMH (V) | NML (V) | VM (V) |
|---:|---:|---:|---:|
| 1× | 0.30 | 0.30 | 0.99 |
| 2× | 0.35 | 0.30 | 1.20 |
| 3× | 0.40 | 0.30 | 1.25 |
| 4× | 0.42 | 0.27 | 1.30 |
| 5× | 0.42 | 0.27 | 1.44 |

The comparison demonstrates that transistor sizing influences the switching threshold and the noise margins of a CMOS inverter.

## 8. Practical Experiment — SKY130 and NGSpice

### 8.1 Simulation Setup

The CMOS inverter was simulated using the SkyWater SKY130 PDK.

| Parameter | Value |
|---|---|
| Technology | SKY130 |
| Simulator | NGSpice |
| Process Corner | TT |
| Supply Voltage | 1.8 V |
| PMOS Model | `pfet_01v8` |
| NMOS Model | `nfet_01v8` |
| PMOS Width | 1 µm |
| NMOS Width | 0.36 µm |
| Channel Length | 0.15 µm |
| Load Capacitance | 50 fF |

### 8.2 Navigate to the Design Directory

```bash
cd ~/sky130CircuitDesignWorkshop
cd design
ls
```

### 8.3 DC Sweep Analysis

The DC sweep was configured to vary the input voltage from 0 V to 1.8 V in steps of 0.01 V.

```spice
.dc Vin 0 1.8 0.01
```

### 8.4 Run the Simulation

Netlist:

`day4_inv_noise_margin_wp1_wn036.spice`

Execute:

```bash
ngspice day4_inv_noise_margin_wp1_wn036.spice
```

Inside the NGSpice terminal:

```spice
run
plot v(out) vs v(in)
```

## 9. Simulation Results

### 9.1 Voltage Transfer Characteristics

The simulated VTC shows the relationship between the input voltage and output voltage of the CMOS inverter.

**Observations:**

- At low input voltage, the output remains HIGH.
- As the input voltage increases, the output voltage decreases.
- The transition occurs approximately between 0.85 V and 0.90 V.
- At high input voltage, the output approaches LOW.

<img width="1917" height="1198" alt="CMOS inverter voltage transfer characteristics" src="https://github.com/user-attachments/assets/f900a440-5ee9-475a-a04b-d473de27c0ef" />

### 9.2 Cursor Measurements

Two points were inspected using the NGSpice plot cursor.

| Measurement | Input Voltage | Output Voltage |
|---|---:|---:|
| Point 1 | 0.742553 V | 1.74545 V |
| Point 2 | 0.989362 V | 0.0927273 V |

<img width="1915" height="1056" alt="NGSpice cursor measurements" src="https://github.com/user-attachments/assets/09b10ea5-6af0-4c88-8b07-9ca9153dc377" />

**Note:** These are cursor coordinates on the VTC, not verified unity-gain measurements. The values of \(V_{IL}\) and \(V_{IH}\) must be identified from the points where the VTC slope is \(-1\). Therefore, numerical noise margins are not reported from these cursor readings.

## 10. Key Learnings

- Understood the static operation of a CMOS inverter.
- Studied the relationship between input and output voltages through VTC analysis.
- Learned the significance of \(V_{IL}\), \(V_{IH}\), \(V_{OL}\), and \(V_{OH}\).
- Understood how unity-gain points define input voltage limits.
- Learned how HIGH and LOW noise margins are determined.
- Studied the influence of transistor sizing on switching behaviour.
- Performed DC sweep analysis using NGSpice and the SKY130 PDK.

## 11. Conclusion

Day 04 provided an understanding of the static behaviour and noise margin characteristics of a CMOS inverter.

The DC sweep simulation using NGSpice demonstrated the inverter's voltage transfer characteristics and switching behaviour. The session also established the relationship between transistor sizing, switching threshold, and noise margins.

This analysis provides a foundation for understanding the noise immunity and reliable operation of CMOS digital circuits.
