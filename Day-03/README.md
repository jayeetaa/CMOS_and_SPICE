# CMOS and SPICE — Day 03
## CMOS Inverter Characteristics, Switching Threshold and Transient Analysis

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130  
**Technology:** SkyWater SKY130 PDK  
**Simulator:** Ngspice 45.2  
**Process Corner:** TT (Typical-Typical)  
**Temperature:** 27 °C

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [MOSFET as a Switch and CMOS Inverter Operation](#2-mosfet-as-a-switch-and-cmos-inverter-operation)
3. [Voltage Transfer Characteristics](#3-voltage-transfer-characteristics-vtc)
4. [CMOS Inverter Operating Regions](#4-cmos-inverter-operating-regions)
5. [SPICE Deck and Simulation Setup](#5-spice-deck-and-simulation-setup)
6. [Static Behaviour and Switching Threshold](#6-static-behaviour-and-switching-threshold)
7. [Analytical Derivation of Switching Threshold](#7-analytical-derivation-of-switching-threshold)
8. [Effect of Transistor Sizing](#8-effect-of-transistor-sizing)
9. [Lab 1 – DC Analysis Using SKY130](#9-lab-1--dc-analysis-using-sky130)
10. [Dynamic Behaviour of CMOS Inverter](#10-dynamic-behaviour-of-cmos-inverter)
11. [Lab 2 – Transient Analysis Using SKY130](#11-lab-2--transient-analysis-using-sky130)
12. [Rise Time, Fall Time and Propagation Delay](#12-rise-time-fall-time-and-propagation-delay)
13. [Results and Conclusion](#13-results-and-conclusion)

---

## 1. Introduction

A CMOS inverter is one of the fundamental building blocks of digital integrated circuits. It consists of complementary NMOS and PMOS transistors connected in such a way that the output logic level is the inverse of the input.

Day 03 focuses on understanding the **static and dynamic characteristics of a CMOS inverter** using theoretical analysis and SPICE simulations.

### Objectives

- Understand NMOS and PMOS switching behaviour.
- Study CMOS inverter operation.
- Analyse the Voltage Transfer Characteristic (VTC).
- Understand the five operating regions of a CMOS inverter.
- Derive the inverter switching threshold.
- Study the influence of transistor sizing.
- Perform DC and transient simulations using the SKY130 PDK.
- Understand rise time, fall time and propagation delay.
- Relate inverter sizing to clock buffer design.

---

## 2. MOSFET as a Switch and CMOS Inverter Operation

A MOSFET can be treated as a voltage-controlled switch. Its switching state depends on the voltage between its gate and source terminals.

### 2.1 NMOS Transistor

The NMOS turns ON when its gate-to-source voltage exceeds its threshold voltage.

$$
V_{GS} > V_{TN}
$$

The NMOS remains OFF when:

$$
V_{GS} < V_{TN}
$$

- **ON:** Provides a conducting path between drain and source.
- **OFF:** Behaves approximately like an open switch.

### 2.2 PMOS Transistor

The PMOS turns ON when the source-to-gate voltage exceeds the magnitude of its threshold voltage.

$$
V_{SG} > |V_{TP}|
$$

The PMOS remains OFF when:

$$
V_{SG} < |V_{TP}|
$$

### 2.3 NMOS and PMOS Comparison

| Parameter | NMOS | PMOS |
|---|---|---|
| Channel carriers | Electrons | Holes |
| ON condition | HIGH input | LOW input |
| OFF condition | LOW input | HIGH input |
| Network | Pull-down | Pull-up |
| Carrier mobility | Higher | Lower |
| Strong logic level | Logic 0 | Logic 1 |

### 2.4 CMOS Inverter Structure

A CMOS inverter consists of one PMOS transistor and one NMOS transistor.

- PMOS source and bulk are connected to \(V_{DD}\).
- NMOS source and bulk are connected to ground.
- Both gate terminals are connected to the input.
- Both drain terminals are connected to the output.
- A load capacitance can be connected between the output and ground.

### Inverter Operation

**Case 1 – Input LOW**

When the input is LOW:

- PMOS turns ON.
- NMOS turns OFF.
- The load capacitance charges through the PMOS.
- Output becomes HIGH.

**Case 2 – Input HIGH**

When the input is HIGH:

- PMOS turns OFF.
- NMOS turns ON.
- The load capacitance discharges through the NMOS.
- Output becomes LOW.

### Truth Table

| Input | PMOS | NMOS | Output |
|---|---|---|---|
| 0 | ON | OFF | 1 |
| 1 | OFF | ON | 0 |

Therefore, the CMOS inverter performs the logical NOT operation.

$$
Y = \overline{A}
$$

---

## 3. Voltage Transfer Characteristics (VTC)

The Voltage Transfer Characteristic represents the relationship between the input voltage and output voltage of a CMOS inverter.

$$
V_{out} = f(V_{in})
$$

The VTC is obtained by sweeping the input voltage from 0 V to \(V_{DD}\) and recording the corresponding output voltage.

As the input voltage increases, the output voltage decreases.

### 3.1 Terminal Voltage Relationships

For the NMOS, the source is connected to ground.

$$
V_{GS,n} = V_{in}
$$

$$
V_{DS,n} = V_{out}
$$

For the PMOS, the source is connected to \(V_{DD}\).

$$
V_{SG,p} = V_{DD} - V_{in}
$$

$$
V_{SD,p} = V_{DD} - V_{out}
$$

### 3.2 VTC Construction

The VTC can be constructed by analysing the NMOS and PMOS drain currents for different input voltages.

At steady state, the current magnitudes through both transistors are equal:

$$
I_{D,n} = |I_{D,p}|
$$

The corresponding output voltage is obtained for each input voltage. Plotting these input-output pairs produces the VTC curve.

### Important VTC Characteristics

- Output remains HIGH for a LOW input.
- Output remains LOW for a HIGH input.
- A steep transition occurs in the switching region.
- The switching threshold is determined by the relative drive strengths of NMOS and PMOS.

---

## 4. CMOS Inverter Operating Regions

A CMOS inverter operates through five regions depending on the input and output voltages.

| Region | NMOS | PMOS | Output Behaviour |
|---|---|---|---|
| 1 | Cutoff | Linear | Output HIGH |
| 2 | Saturation | Linear | Output starts decreasing |
| 3 | Saturation | Saturation | Rapid output transition |
| 4 | Linear | Saturation | Output approaches LOW |
| 5 | Linear | Cutoff | Output LOW |

### Region 1 – NMOS Cutoff, PMOS Linear

- NMOS is OFF.
- PMOS is ON.
- Output is approximately equal to \(V_{DD}\).

### Region 2 – NMOS Saturation, PMOS Linear

- NMOS starts conducting.
- PMOS continues conducting.
- Output voltage starts decreasing.

### Region 3 – Both Transistors in Saturation

- Both transistors conduct.
- Their drain currents balance at the output.
- A small change in input produces a large change in output.

This is the important region for switching-threshold analysis.

### Region 4 – NMOS Linear, PMOS Saturation

- NMOS provides a strong pull-down path.
- PMOS remains in saturation.
- Output approaches ground.

### Region 5 – NMOS Linear, PMOS Cutoff

- NMOS is ON.
- PMOS is OFF.
- Output is approximately zero.

---

## 5. SPICE Deck and Simulation Setup

A SPICE deck is a text file containing circuit connections, transistor models, component values, voltage sources and simulation commands.

### 5.1 Including the SKY130 Library

The typical-typical process corner is selected using:

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

### 5.2 Transistor Terminal Order

The SKY130 transistor subcircuit terminal order is:

**Drain → Gate → Source → Bulk**

PMOS instance:

```spice
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
```

NMOS instance:

```spice
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15
```

### 5.3 Load Capacitance

```spice
Cload out 0 50f
```

The load capacitance represents the capacitive load at the inverter output, including interconnect and following-stage input capacitance.

It affects the time required for the output to charge and discharge.

### 5.4 Simulation Flow

```text
Circuit Design
      |
      v
SPICE Netlist
      |
      v
Technology Library
      |
      v
Ngspice Simulation
      |
      v
Waveform Generation
      |
      v
Result Analysis
```

### Useful Ngspice Commands

| Command | Description |
|---|---|
| `ngspice` | Launch simulator |
| `source <file>` | Load a netlist |
| `run` | Execute simulation |
| `setplot` | List available datasets |
| `setplot dc1` | Select DC dataset |
| `setplot tran1` | Select transient dataset |
| `display` | List available vectors |
| `plot out vs in` | Plot VTC |
| `plot v(out) v(in)` | Plot transient waveforms |
| `quit` | Exit simulator |

---

## 6. Static Behaviour and Switching Threshold

Static analysis studies the steady-state characteristics of a CMOS inverter.

Important parameters include switching threshold, output voltage levels, voltage gain and transistor sizing.

### 6.1 Switching Threshold

The switching threshold \(V_M\) is the input voltage at which the input and output voltages are equal.

$$
\boxed{V_{in} = V_{out} = V_M}
$$

It can be identified graphically from the intersection of the VTC curve and the reference line:

$$
V_{out} = V_{in}
$$

For a symmetric inverter, the ideal switching threshold is approximately half the supply voltage.

$$
V_M = \frac{V_{DD}}{2}
$$

For a 2.5 V supply:

$$
V_M = \frac{2.5}{2} = 1.25\text{ V}
$$

For a 1.8 V supply:

$$
V_M = \frac{1.8}{2} = 0.9\text{ V}
$$

### 6.2 Threshold Voltage vs Switching Threshold

| Parameter | MOSFET Threshold Voltage | Inverter Switching Threshold |
|---|---|---|
| Symbol | \(V_T\) | \(V_M\) |
| Applies to | Individual MOSFET | CMOS inverter |
| Meaning | Voltage associated with channel formation | Input voltage at which input equals output |
| Depends on | Device and process parameters | Relative NMOS and PMOS strengths |
| Obtained from | \(I_D\)-\(V_{GS}\) characteristics | VTC curve |

### 6.3 Current at the Switching Threshold

At the switching threshold, both transistors conduct and establish a direct current path between the supply and ground.

The current balance is:

$$
I_{D,n} = |I_{D,p}|
$$

This produces short-circuit current while the inverter is switching. If the input is held near the switching threshold, both transistors may continue conducting and consume static power.

---

## 7. Analytical Derivation of Switching Threshold

The switching threshold can be derived by equating the drain-current magnitudes of the NMOS and PMOS transistors.

At the switching point:

$$
V_{in}=V_{out}=V_M
$$

Under DC steady-state conditions, the load capacitor draws no current.

Therefore, the current balance condition is:

$$
I_{D,n}=|I_{D,p}|
$$

### 7.1 Velocity-Saturation Current Model

Using the simplified velocity-saturation model and neglecting channel-length modulation:

$$
I_D=\mu C_{ox}\frac{W}{L}
\left[
(V_{GS}-V_T)V_{DSAT}
-\frac{V_{DSAT}^{2}}{2}
\right]
$$

Define the NMOS and PMOS gain factors:

$$
K_n=\mu_n C_{ox}\frac{W_n}{L_n}
$$

$$
K_p=\mu_p C_{ox}\frac{W_p}{L_p}
$$

### 7.2 NMOS Drain Current

At the switching threshold:

$$
V_{GS,n}=V_M
$$

Therefore, the NMOS drain current is:

$$
I_{D,n}=K_n
\left[
(V_M-V_{TN})V_{DSAT,n}
-\frac{V_{DSAT,n}^{2}}{2}
\right]
$$

Taking \(V_{DSAT,n}\) as a positive magnitude:

$$
I_{D,n}=K_n V_{DSAT,n}
\left[
V_M-V_{TN}-\frac{V_{DSAT,n}}{2}
\right]
$$

### 7.3 PMOS Drain Current Magnitude

For the PMOS:

$$
V_{SG,p}=V_{DD}-V_M
$$

Using positive magnitudes for the PMOS threshold voltage and saturation voltage:

$$
|I_{D,p}|=K_p
\left[
(V_{DD}-V_M-|V_{TP}|)|V_{DSAT,p}|
-\frac{|V_{DSAT,p}|^2}{2}
\right]
$$

Rearranging:

$$
|I_{D,p}|=K_p|V_{DSAT,p}|
\left[
V_{DD}-V_M-|V_{TP}|
-\frac{|V_{DSAT,p}|}{2}
\right]
$$

### 7.4 Defining the Current Ratio

From the current balance condition:

$$
I_{D,n}=|I_{D,p}|
$$

Substituting the NMOS and PMOS current expressions:

$$
\begin{aligned}
&K_n V_{DSAT,n}
\left[
V_M-V_{TN}-\frac{V_{DSAT,n}}{2}
\right]
\\
={}&K_p|V_{DSAT,p}|
\left[
V_{DD}-V_M-|V_{TP}|
-\frac{|V_{DSAT,p}|}{2}
\right]
\end{aligned}
$$

Define the ratio \(R\) as:

$$
\boxed{
R=\frac{K_p|V_{DSAT,p}|}
{K_n V_{DSAT,n}}
}
$$

Dividing both sides by \(K_n V_{DSAT,n}\):

$$
V_M-V_{TN}-\frac{V_{DSAT,n}}{2}
=
R\left[
V_{DD}-V_M-|V_{TP}|
-\frac{|V_{DSAT,p}|}{2}
\right]
$$

### 7.5 Expanding and Rearranging

Expanding the right-hand side:

$$
\begin{aligned}
V_M-V_{TN}-\frac{V_{DSAT,n}}{2}
={}&RV_{DD}-RV_M-R|V_{TP}|
\\
&-\frac{R|V_{DSAT,p}|}{2}
\end{aligned}
$$

Collecting the \(V_M\) terms:

$$
\begin{aligned}
V_M+RV_M
={}&V_{TN}+\frac{V_{DSAT,n}}{2}
\\
&+RV_{DD}-R|V_{TP}|
-\frac{R|V_{DSAT,p}|}{2}
\end{aligned}
$$

Therefore:

$$
V_M(1+R)
=
V_{TN}+\frac{V_{DSAT,n}}{2}
+R\left[
V_{DD}-|V_{TP}|
-\frac{|V_{DSAT,p}|}{2}
\right]
$$

### 7.6 Final Switching Threshold Equation

Dividing both sides by \(1+R\):

$$
\boxed{
V_M=
\frac{
V_{TN}+\frac{V_{DSAT,n}}{2}
+R\left[
V_{DD}-|V_{TP}|
-\frac{|V_{DSAT,p}|}{2}
\right]
}{
1+R
}
}
$$

For a simplified approximation where the threshold-voltage and saturation-voltage offsets are neglected:

$$
\boxed{
V_M\approx\frac{R V_{DD}}{1+R}
}
$$

### 7.7 Symmetric Inverter Condition

For balanced NMOS and PMOS drive strengths:

$$
R=1
$$

Substituting \(R=1\) into the simplified switching-threshold equation:

$$
V_M=\frac{1\times V_{DD}}{1+1}
$$

Therefore:

$$
\boxed{V_M=\frac{V_{DD}}{2}}
$$

This represents the ideal midpoint switching condition.

**Note:** This derivation uses a simplified velocity-saturation current model. It should not be mixed with the long-channel square-law model, which produces a different switching-threshold expression.
---

## 8. Effect of Transistor Sizing

The relative dimensions of NMOS and PMOS transistors influence their drive strengths, switching threshold and propagation delays.

### 8.1 Transistor Aspect Ratio

The aspect ratio is defined as:

$$
\boxed{\text{Aspect Ratio} = \frac{W}{L}}
$$

Where:

- \(W\) = Transistor channel width.
- \(L\) = Transistor channel length.

The transistor gain factors are:

$$
K_n = \mu_n C_{ox}\frac{W_n}{L_n}
$$

$$
K_p = \mu_p C_{ox}\frac{W_p}{L_p}
$$

Since electron mobility is generally greater than hole mobility:

$$
\mu_n > \mu_p
$$

For equal transistor dimensions, the NMOS generally has stronger drive capability than the PMOS.

### 8.2 Why Is the PMOS Made Wider?

To compensate for the lower hole mobility, the PMOS is often designed with a larger width.

For approximately balanced drive strengths:

$$
\mu_n\frac{W_n}{L_n}
\approx
\mu_p\frac{W_p}{L_p}
$$

For equal channel lengths:

$$
\boxed{
\frac{W_p}{W_n}
\approx
\frac{\mu_n}{\mu_p}
}
$$

The actual ratio depends on the technology, transistor models and design requirements.

### 8.3 Effect of Increasing PMOS Width

- Increases PMOS pull-up strength.
- Improves output charging capability.
- Reduces output rising delay.
- Moves the switching threshold towards a higher input voltage.
- May increase loading on the preceding logic stage.

### 8.4 Effect of Increasing NMOS Width

- Increases NMOS pull-down strength.
- Improves output discharging capability.
- Reduces output falling delay.
- Moves the switching threshold towards a lower input voltage.

### 8.5 Lecture Sizing Comparison – 2.5 V Reference

The following configurations illustrate how increasing PMOS width changes the switching characteristics.

| Parameter | Equal Widths | PMOS 2.5× Wider |
|---|---:|---:|
| Supply voltage | 2.5 V | 2.5 V |
| NMOS width | 0.375 µm | 0.375 µm |
| PMOS width | 0.375 µm | 0.9375 µm |
| Channel length | 0.25 µm | 0.25 µm |
| NMOS W/L | 1.5 | 1.5 |
| PMOS W/L | 1.5 | 3.75 |
| Switching threshold | ≈ 0.98 V | ≈ 1.2 V |

The supply midpoint is:

$$
V_M = \frac{2.5}{2}=1.25\text{ V}
$$

Increasing the PMOS width strengthens the pull-up network and moves the switching threshold closer to the supply midpoint.

### 8.6 Other PMOS Width Ratios

For a fixed NMOS width of 0.375 µm and channel length of 0.25 µm:

| PMOS Ratio | NMOS W/L | PMOS W/L |
|---|---:|---:|
| 1× | 1.5 | 1.5 |
| 2× | 1.5 | 3.0 |
| 2.5× | 1.5 | 3.75 |
| 3× | 1.5 | 4.5 |
| 4× | 1.5 | 6.0 |
| 5× | 1.5 | 7.5 |

Increasing PMOS width indefinitely is not ideal because it increases transistor area, gate capacitance, diffusion capacitance and the load seen by the previous stage.

The final sizing ratio must balance power, performance and area.

---

## 9. Lab 1 – DC Analysis Using SKY130

### Objective

To simulate the DC Voltage Transfer Characteristic of a CMOS inverter using the SKY130 PDK and determine its approximate switching threshold.

### 9.1 Simulation Parameters

| Parameter | Value |
|---|---|
| Simulator | Ngspice 45.2 |
| Technology | SKY130 |
| Process corner | TT |
| Temperature | 27 °C |
| Supply voltage | 1.8 V |
| NMOS width | 0.36 µm |
| PMOS width | 0.84 µm |
| Channel length | 0.15 µm |
| Load capacitance | 50 fF |

### 9.2 Aspect Ratio Calculation

For the NMOS:

$$
\frac{W_n}{L_n} = \frac{0.36}{0.15}=2.4
$$

For the PMOS:

$$
\frac{W_p}{L_p} = \frac{0.84}{0.15}=5.6
$$

PMOS-to-NMOS width ratio:

$$
\frac{W_p}{W_n}=\frac{0.84}{0.36}\approx2.33
$$

### 9.3 DC Simulation Netlist

**File:** `spice/inverter_dc.spice`

```spice
* CMOS Inverter DC Analysis

.temp 27

* SKY130 Technology Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* PMOS: Drain Gate Source Bulk
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15

* NMOS: Drain Gate Source Bulk
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

* Load Capacitance
Cload out 0 50f

* Voltage Sources
Vdd vdd 0 1.8
Vin in 0 1.8

* Operating Point and DC Sweep
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
plot v(out) vs v(in)
.endc

.end
```

### 9.4 Run the Simulation

```bash
ngspice spice/inverter_dc.spice
```

DC sweep command:

```spice
.dc Vin 0 1.8 0.01
```

The input voltage is swept from 0 V to 1.8 V in 0.01 V increments.

The number of sweep points is:

$$
N = \frac{1.8-0}{0.01}+1
$$

$$
\boxed{N=181\text{ points}}
$$

### 9.5 Simulation Result and Observations

The DC simulation produces the CMOS inverter VTC.

**Expected observations:**

- At LOW input, the output remains near 1.8 V.
- As the input increases, the output begins to decrease.
- A steep transition occurs around the switching region.
- At HIGH input, the output approaches 0 V.

Approximate values observed from the waveform:

| Input Voltage | Output Voltage |
|---:|---:|
| 0 V | 1.8 V |
| 0.5 V | 1.8 V |
| 0.7 V | 1.77 V |
| 0.8 V | 1.60 V |
| 0.9 V | 0.63 V |
| 1.0 V | 0.09 V |
| 1.2 V | 0.01 V |
| 1.8 V | ≈ 0 V |

*Values are approximate readings from the simulation waveform.*

### 9.6 Extracting the Switching Threshold

The switching threshold occurs where:

$$
V_{out}=V_{in}
$$

The ideal supply midpoint is:

$$
V_{M,\text{ideal}}=\frac{1.8}{2}=0.9\text{ V}
$$

The approximate switching threshold observed in the simulation is:

$$
V_M\approx0.88\text{ V}
$$

Difference from the ideal midpoint:

$$
\Delta V_M=0.90-0.88
$$

$$
\boxed{\Delta V_M\approx20\text{ mV}}
$$

### Ngspice Measurement

```spice
setplot dc1
let diffio = v(out)-v(in)
meas dc vm find v(in) when diffio=0 cross=1
```

### Observations

- The inverter produces complementary logic levels.
- Output HIGH is approximately 1.8 V.
- Output LOW is approximately 0 V.
- The VTC shows a steep transition region.
- The switching threshold is close to the supply midpoint.

---

## 10. Dynamic Behaviour of CMOS Inverter

Dynamic behaviour describes how the output voltage changes when the input voltage varies with time.

The load capacitance requires finite time to charge and discharge. Therefore, the output does not change instantaneously.

### 10.1 Charging of Load Capacitance

When the input changes from HIGH to LOW:

- PMOS turns ON.
- NMOS turns OFF.
- Current flows from \(V_{DD}\) through the PMOS.
- The output capacitance charges.

Using a first-order RC model:

$$
V_{out}(t)=V_{DD}
\left(
1-e^{-\frac{t}{R_p C_L}}
\right)
$$

The PMOS charging time constant is:

$$
\boxed{\tau_p=R_p C_L}
$$

### 10.2 Discharging of Load Capacitance

When the input changes from LOW to HIGH:

- NMOS turns ON.
- PMOS turns OFF.
- The load capacitance discharges through the NMOS.

The output voltage is approximately:

$$
V_{out}(t)=V_{DD}e^{-\frac{t}{R_n C_L}}
$$

The NMOS discharging time constant is:

$$
\boxed{\tau_n=R_n C_L}
$$

### 10.3 Effect of Load Capacitance

The charge stored in a capacitor is:

$$
Q=C_L V
$$

The capacitor current is:

$$
I=C_L\frac{dV_{out}}{dt}
$$

For approximately constant charging or discharging current:

$$
t\approx\frac{C_L\Delta V}{I}
$$

Therefore, increasing the load capacitance increases the charging and discharging time.

| Load Capacitance | Charging Time | Discharging Time | Propagation Delay |
|---|---|---|---|
| Lower | Decreases | Decreases | Decreases |
| Higher | Increases | Increases | Increases |

---

## 11. Lab 2 – Transient Analysis Using SKY130

### Objective

To analyse the time-domain switching behaviour of the CMOS inverter and observe the charging and discharging of the output load capacitance.

The transistor dimensions, supply voltage and load capacitance remain unchanged from the DC simulation. The DC input source is replaced by a periodic pulse source.

### 11.1 Transient Simulation Netlist

**File:** `spice/inverter_tran.spice`

```spice
* CMOS Inverter Transient Analysis

.temp 27

* SKY130 Technology Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* PMOS: Drain Gate Source Bulk
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15

* NMOS: Drain Gate Source Bulk
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

* Load Capacitance
Cload out 0 50f

* Supply Voltage
Vdd vdd 0 1.8

* Input Pulse
Vin in 0 PULSE(0 1.8 0 0.1n 0.1n 2n 4n)

* Transient Analysis
.tran 1n 10n

.control
run
plot v(out) v(in)
.endc

.end
```

### 11.2 Run the Simulation

```bash
ngspice spice/inverter_tran.spice
```

### 11.3 Pulse Input Parameters

General pulse syntax:

```spice
PULSE(V1 V2 TD TR TF PW PER)
```

| Parameter | Description | Value |
|---|---|---|
| V1 | Initial voltage | 0 V |
| V2 | Pulsed voltage | 1.8 V |
| TD | Initial delay | 0 ns |
| TR | Rise time | 0.1 ns |
| TF | Fall time | 0.1 ns |
| PW | Pulse width | 2 ns |
| PER | Period | 4 ns |

The input frequency is:

$$
f=\frac{1}{T}
$$

$$
f=\frac{1}{4\times10^{-9}}
$$

$$
\boxed{f=250\text{ MHz}}
$$

### 11.4 Transient Analysis Command

```spice
.tran 1n 10n
```

- First parameter: requested output time step.
- Second parameter: total simulation duration.

The simulation runs for 10 ns.

For more accurate edge and delay measurements, a finer time resolution can be used:

```spice
.tran 1p 10n 0 1p
```

### 11.5 Waveform Behaviour

| Input Transition | Output Transition | Operation |
|---|---|---|
| LOW → HIGH | HIGH → LOW | Discharging |
| HIGH → LOW | LOW → HIGH | Charging |

The output waveform is the inverted version of the input waveform.

The output transitions are curved rather than instantaneous because the load capacitance takes finite time to charge and discharge.

### Observations

- Output voltage switches between approximately 0 V and 1.8 V.
- Output follows the inverse of the input.
- Output transitions occur after finite propagation delays.
- The load capacitance affects switching speed.
- The transistor drive strengths determine charging and discharging capability.

---

## 12. Rise Time, Fall Time and Propagation Delay

Rise time, fall time and propagation delay are important parameters used to evaluate the switching performance of a digital circuit.

### 12.1 Rise Time

Rise time is the time taken by the output voltage to increase from 10% to 90% of its final value.

For \(V_{DD}=1.8\text{ V}\):

$$
V_{10\%}=0.1\times1.8=0.18\text{ V}
$$

$$
V_{90\%}=0.9\times1.8=1.62\text{ V}
$$

Rise time:

$$
\boxed{t_r=t_{90\%}-t_{10\%}}
$$

For a first-order RC response:

$$
t_r\approx2.2R_p C_L
$$

### 12.2 Fall Time

Fall time is the time taken by the output voltage to decrease from 90% to 10% of its initial value.

$$
\boxed{t_f=t_{10\%}-t_{90\%}}
$$

For a first-order RC response:

$$
t_f\approx2.2R_n C_L
$$

### 12.3 Reference Voltage for Propagation Delay

Propagation delay is measured using the 50% supply-voltage reference.

$$
V_{50\%}=\frac{V_{DD}}{2}
$$

For a 1.8 V supply:

$$
V_{50\%}=\frac{1.8}{2}=0.9\text{ V}
$$

### 12.4 High-to-Low Propagation Delay

The high-to-low propagation delay is the time difference between the rising input crossing and the falling output crossing at 50% of the supply voltage.

$$
\boxed{
t_{pHL}=
t_{\text{out, falling}}-
t_{\text{in, rising}}
}
$$

Approximate RC expression:

$$
t_{pHL}\approx0.69R_n C_L
$$

### 12.5 Low-to-High Propagation Delay

The low-to-high propagation delay is the time difference between the falling input crossing and the rising output crossing at 50% of the supply voltage.

$$
\boxed{
t_{pLH}=
t_{\text{out, rising}}-
t_{\text{in, falling}}
}
$$

Approximate RC expression:

$$
t_{pLH}\approx0.69R_p C_L
$$

### 12.6 Average Propagation Delay

The average propagation delay is:

$$
\boxed{
t_p=\frac{t_{pHL}+t_{pLH}}{2}
}
$$

For balanced switching:

$$
t_{pHL}\approx t_{pLH}
$$

### 12.7 Delay Estimated from the SKY130 Waveform

Approximate values visually estimated from the transient waveform:

| Parameter | Input Crossing | Output Crossing | Delay |
|---|---:|---:|---:|
| \(t_{pHL}\) | 4.05 ns | 4.34 ns | 0.29 ns |
| \(t_{pLH}\) | 6.15 ns | 6.49 ns | 0.34 ns |

Average propagation delay:

$$
t_p=\frac{0.29+0.34}{2}
$$

$$
\boxed{t_p=0.315\text{ ns}\approx315\text{ ps}}
$$

**Note:** These delay values are visual estimates from the waveform, not precision measurements.

### 12.8 Accurate Measurement Using Ngspice

For accurate timing measurements, use a finer transient step:

```spice
.tran 1p 10n 0 1p
```

Then use the following measurement commands:

```spice
* High-to-low propagation delay
meas tran tphl trig v(in) val=0.9 rise=2 targ v(out) val=0.9 fall=2

* Low-to-high propagation delay
meas tran tplh trig v(in) val=0.9 fall=2 targ v(out) val=0.9 rise=2

* Output rise time
meas tran trise trig v(out) val=0.18 rise=2 targ v(out) val=1.62 rise=2

* Output fall time
meas tran tfall trig v(out) val=1.62 fall=2 targ v(out) val=0.18 fall=2

* Average propagation delay
let tpavg = (tphl + tplh)/2
print tpavg
```

### 12.9 Connection to Clock Buffer Design

In digital circuits, balanced rise and fall delays are important for maintaining clock pulse width and duty cycle.

Unequal rise and fall delays can introduce duty-cycle distortion.

Clock Tree Synthesis (CTS) uses clock buffers and clock cells to distribute the clock signal across sequential elements.

Important requirements include:

- Controlled clock transitions.
- Balanced rise and fall delays.
- Suitable drive strength.
- Proper clock distribution.
- Acceptable clock skew and timing behaviour.

A suitable PMOS-to-NMOS sizing ratio helps achieve balanced switching characteristics.

---

## 13. Results and Conclusion

### 13.1 Summary of SKY130 Simulation Results

| Parameter | Result |
|---|---:|
| Supply voltage | 1.8 V |
| NMOS width | 0.36 µm |
| PMOS width | 0.84 µm |
| Channel length | 0.15 µm |
| NMOS W/L | 2.4 |
| PMOS W/L | 5.6 |
| PMOS-to-NMOS width ratio | 2.33 |
| Load capacitance | 50 fF |
| DC sweep points | 181 |
| Output HIGH | ≈ 1.8 V |
| Output LOW | ≈ 0 V |
| Ideal switching threshold | 0.9 V |
| Estimated switching threshold | ≈ 0.88 V |
| Input pulse period | 4 ns |
| Input pulse frequency | 250 MHz |
| Transient duration | 10 ns |
| Estimated \(t_{pHL}\) | ≈ 290 ps |
| Estimated \(t_{pLH}\) | ≈ 340 ps |
| Estimated average delay | ≈ 315 ps |

### 13.2 Key Learnings

- Understood NMOS and PMOS operation as voltage-controlled switches.
- Studied CMOS inverter operation and its truth table.
- Analysed the Voltage Transfer Characteristic.
- Understood the five operating regions of a CMOS inverter.
- Derived the switching threshold using a velocity-saturation model.
- Studied the effect of PMOS and NMOS sizing.
- Performed DC simulation using the SKY130 PDK.
- Performed transient simulation using a pulse input.
- Understood load-capacitance charging and discharging.
- Analysed rise time, fall time and propagation delay.
- Studied the relationship between inverter sizing and clock buffer design.

### 13.3 Conclusion

Day 03 focused on the static and dynamic behaviour of a CMOS inverter through theoretical analysis and practical SPICE simulations using the SKY130 PDK.

The DC simulation demonstrated the inverter Voltage Transfer Characteristic and produced an approximate switching threshold of 0.88 V for a 1.8 V supply.

The transistor sizing study showed how the relative PMOS and NMOS drive strengths influence the switching threshold and switching delays. The transient simulation demonstrated the charging and discharging behaviour of the output load capacitance and the effect of finite propagation delay.

These concepts provide a foundation for understanding CMOS standard-cell behaviour, transistor sizing, timing characteristics and clock buffer design in VLSI.

---

## References

1. VSD – CMOS Circuit Design and SPICE Simulations using SKY130.
2. SkyWater SKY130 Process Design Kit.
3. Ngspice Circuit Simulator Documentation.
