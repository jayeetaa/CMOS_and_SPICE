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
2. [MOSFET as a Switch and CMOS Inverter](#2-mosfet-as-a-switch-and-cmos-inverter)
3. [Voltage Transfer Characteristics and Operating Regions](#3-voltage-transfer-characteristics-and-operating-regions)
4. [Switching Threshold](#4-switching-threshold)
5. [Effect of Transistor Sizing](#5-effect-of-transistor-sizing)
6. [SPICE Setup and SKY130 Configuration](#6-spice-setup-and-sky130-configuration)
7. [Lab 1 – DC Analysis Using SKY130](#7-lab-1--dc-analysis-using-sky130)
8. [Dynamic Behaviour and Lab 2 – Transient Analysis](#8-dynamic-behaviour-and-lab-2--transient-analysis)
9. [Rise Time, Fall Time and Propagation Delay](#9-rise-time-fall-time-and-propagation-delay)
10. [Results, Conclusion and References](#10-results-conclusion-and-references)

---

## 1. Introduction

A CMOS inverter is one of the fundamental building blocks of digital integrated circuits. It consists of complementary NMOS and PMOS transistors connected to produce an output that is the logical inverse of the input.

Day 03 focuses on understanding the **static and dynamic characteristics of a CMOS inverter** through theoretical analysis and SPICE simulations using the SKY130 PDK.

### Objectives

- Understand NMOS and PMOS switching behaviour.
- Study CMOS inverter operation and its Voltage Transfer Characteristic (VTC).
- Understand the operating regions of a CMOS inverter.
- Study the switching threshold and transistor sizing.
- Perform DC and transient simulations using Ngspice.
- Analyse rise time, fall time and propagation delay.
- Understand the relationship between inverter sizing and clock buffer design.

---

## 2. MOSFET as a Switch and CMOS Inverter

A MOSFET acts as a voltage-controlled switch. Its switching state depends on the voltage applied between its gate and source terminals.

### 2.1 NMOS Transistor

The NMOS turns ON when:

$$
V_{GS}>V_{TN}
$$

It remains OFF when:

$$
V_{GS}<V_{TN}
$$

- **ON:** Provides a conducting path between drain and source.
- **OFF:** Behaves approximately like an open switch.

### 2.2 PMOS Transistor

The PMOS turns ON when:

$$
V_{SG}>|V_{TP}|
$$

It remains OFF when:

$$
V_{SG}<|V_{TP}|
$$

### 2.3 CMOS Inverter Structure

A CMOS inverter consists of one PMOS and one NMOS transistor.

- PMOS source and bulk are connected to \(V_{DD}\).
- NMOS source and bulk are connected to ground.
- Both gate terminals are connected to the input.
- Both drain terminals are connected to the output.
- A load capacitance can be connected between output and ground.

### Inverter Operation

**Case 1 – Input LOW**

- PMOS turns ON.
- NMOS turns OFF.
- The output capacitance charges through the PMOS.
- Output becomes HIGH.

**Case 2 – Input HIGH**

- PMOS turns OFF.
- NMOS turns ON.
- The output capacitance discharges through the NMOS.
- Output becomes LOW.

### Truth Table

| Input | PMOS | NMOS | Output |
|---|---|---|---|
| 0 | ON | OFF | 1 |
| 1 | OFF | ON | 0 |

Therefore, the CMOS inverter performs the logical NOT operation:

$$
Y=\overline{A}
$$

---

## 3. Voltage Transfer Characteristics and Operating Regions

The Voltage Transfer Characteristic (VTC) represents the relationship between the input and output voltages of a CMOS inverter.

$$
V_{out}=f(V_{in})
$$

The VTC is obtained by sweeping the input voltage from 0 V to \(V_{DD}\) and recording the corresponding output voltage.

As the input voltage increases, the output voltage decreases.

### 3.1 Terminal Voltage Relationships

For the NMOS:

$$
V_{GS,n}=V_{in}
$$

$$
V_{DS,n}=V_{out}
$$

For the PMOS:

$$
V_{SG,p}=V_{DD}-V_{in}
$$

$$
V_{SD,p}=V_{DD}-V_{out}
$$

At steady state, the current magnitudes through both transistors are equal:

$$
I_{D,n}=|I_{D,p}|
$$

### 3.2 CMOS Inverter Operating Regions

A CMOS inverter operates through five regions depending on its input and output voltages.

| Region | NMOS | PMOS | Output Behaviour |
|---|---|---|---|
| 1 | Cutoff | Linear | Output HIGH |
| 2 | Saturation | Linear | Output starts decreasing |
| 3 | Saturation | Saturation | Rapid output transition |
| 4 | Linear | Saturation | Output approaches LOW |
| 5 | Linear | Cutoff | Output LOW |

**Important observations:**

- Region 1: NMOS is OFF and PMOS pulls the output HIGH.
- Region 2: NMOS starts conducting and the output begins decreasing.
- Region 3: Both transistors conduct in saturation, producing the steep transition.
- Region 4: NMOS provides the pull-down path as the output approaches ground.
- Region 5: PMOS is OFF and NMOS pulls the output LOW.

---

## 4. Switching Threshold

The switching threshold \(V_M\) is the input voltage at which the input and output voltages are equal.

$$
\boxed{V_{in}=V_{out}=V_M}
$$

It can be identified graphically from the intersection of the VTC curve and the reference line:

$$
V_{out}=V_{in}
$$

At the switching point, both transistors conduct and their drain-current magnitudes balance:

$$
I_{D,n}=|I_{D,p}|
$$

For an ideal symmetric inverter, the switching threshold is approximately half the supply voltage:

$$
\boxed{V_M=\frac{V_{DD}}{2}}
$$

For a 2.5 V supply:

$$
V_M=\frac{2.5}{2}=1.25\text{ V}
$$

For a 1.8 V supply:

$$
V_M=\frac{1.8}{2}=0.9\text{ V}
$$

### Threshold Voltage vs Switching Threshold

| Parameter | MOSFET Threshold Voltage | Inverter Switching Threshold |
|---|---|---|
| Symbol | \(V_T\) | \(V_M\) |
| Applies to | Individual MOSFET | CMOS inverter |
| Meaning | Voltage associated with channel formation | Input voltage at which input equals output |
| Depends on | Device and process parameters | Relative NMOS and PMOS drive strengths |
| Obtained from | \(I_D\)-\(V_{GS}\) characteristics | VTC curve |

---

## 5. Effect of Transistor Sizing

The relative dimensions of NMOS and PMOS transistors influence their drive strengths, switching threshold and propagation delays.

### 5.1 Transistor Aspect Ratio

The aspect ratio is defined as:

$$
\boxed{\text{Aspect Ratio}=\frac{W}{L}}
$$

Where:

- \(W\) = Transistor channel width.
- \(L\) = Transistor channel length.

The transistor gain factors are:

$$
K_n=\mu_n C_{ox}\frac{W_n}{L_n}
$$

$$
K_p=\mu_p C_{ox}\frac{W_p}{L_p}
$$

Since electron mobility is generally greater than hole mobility:

$$
\mu_n>\mu_p
$$

For equal transistor dimensions, the NMOS generally has stronger drive capability than the PMOS.

### 5.2 Why Is the PMOS Made Wider?

To compensate for lower hole mobility, the PMOS is often designed with a larger width.

For approximately balanced drive strengths:

$$
\mu_n\frac{W_n}{L_n}
\approx
\mu_p\frac{W_p}{L_p}
$$

For equal channel lengths:

$$
\boxed{
\frac{W_p}{W_n}\approx\frac{\mu_n}{\mu_p}
}
$$

The actual ratio depends on the technology, transistor models and design requirements.

### 5.3 Effect of Transistor Width

| Increasing Width | Main Effect |
|---|---|
| PMOS width | Stronger pull-up, faster charging and higher switching threshold |
| NMOS width | Stronger pull-down, faster discharging and lower switching threshold |

Increasing transistor width indefinitely is not ideal because it increases area, gate capacitance, diffusion capacitance and the load seen by the previous stage.

### 5.4 Lecture Sizing Comparison – 2.5 V Reference

The following configurations illustrate how increasing PMOS width changes switching characteristics.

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
V_M=\frac{2.5}{2}=1.25\text{ V}
$$

Increasing PMOS width strengthens the pull-up network and moves the switching threshold closer to the supply midpoint in this comparison.

---

## 6. SPICE Setup and SKY130 Configuration

A SPICE deck is a text file containing circuit connections, transistor models, component values, voltage sources and simulation commands.

### 6.1 Including the SKY130 Library

The typical-typical process corner is selected using:

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

### 6.2 Transistor Terminal Order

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

### 6.3 Load Capacitance

```spice
Cload out 0 50f
```

The load capacitance represents the capacitive load at the inverter output, including interconnect and following-stage input capacitance.

It affects the time required for the output to charge and discharge.

### 6.4 Simulation Flow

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
| `display` | List available vectors |
| `plot v(out) vs v(in)` | Plot VTC |
| `plot v(out) v(in)` | Plot transient waveforms |
| `quit` | Exit simulator |

---

## 7. Lab 1 – DC Analysis Using SKY130

### Objective

To simulate the DC Voltage Transfer Characteristic of a CMOS inverter using the SKY130 PDK and determine its approximate switching threshold.

### 7.1 Simulation Parameters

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

### 7.2 Aspect Ratio Calculation

For the NMOS:

$$
\frac{W_n}{L_n}=\frac{0.36}{0.15}=2.4
$$

For the PMOS:

$$
\frac{W_p}{L_p}=\frac{0.84}{0.15}=5.6
$$

PMOS-to-NMOS width ratio:

$$
\frac{W_p}{W_n}=\frac{0.84}{0.36}\approx2.33
$$

### 7.3 DC Simulation Netlist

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

### 7.4 Run the Simulation

```bash
ngspice spice/inverter_dc.spice
```

The input voltage is swept from 0 V to 1.8 V in 0.01 V increments.

Number of sweep points:

$$
N=\frac{1.8-0}{0.01}+1
$$

$$
\boxed{N=181\text{ points}}
$$

### 7.5 Simulation Result and Observations

The DC simulation produces the CMOS inverter VTC.

**Observations:**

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

The switching threshold occurs where:

$$
V_{out}=V_{in}
$$

Ideal supply midpoint:

$$
V_{M,\text{ideal}}=\frac{1.8}{2}=0.9\text{ V}
$$

Approximate switching threshold observed in the simulation:

$$
\boxed{V_M\approx0.88\text{ V}}
$$

Difference from the ideal midpoint:

$$
\Delta V_M=0.90-0.88=0.02\text{ V}
$$

$$
\boxed{\Delta V_M\approx20\text{ mV}}
$$

---

## 8. Dynamic Behaviour and Lab 2 – Transient Analysis

Dynamic behaviour describes how the output voltage changes when the input voltage varies with time.

The load capacitance requires finite time to charge and discharge. Therefore, the output does not change instantaneously.

### 8.1 Charging of Load Capacitance

When the input changes from HIGH to LOW:

- PMOS turns ON.
- NMOS turns OFF.
- The output capacitance charges through the PMOS.

Using a first-order RC model:

$$
V_{out}(t)=V_{DD}
\left(1-e^{-\frac{t}{R_pC_L}}\right)
$$

The charging time constant is:

$$
\boxed{\tau_p=R_pC_L}
$$

### 8.2 Discharging of Load Capacitance

When the input changes from LOW to HIGH:

- NMOS turns ON.
- PMOS turns OFF.
- The output capacitance discharges through the NMOS.

The output voltage is approximately:

$$
V_{out}(t)=V_{DD}e^{-\frac{t}{R_nC_L}}
$$

The discharging time constant is:

$$
\boxed{\tau_n=R_nC_L}
$$

### 8.3 Effect of Load Capacitance

The charge stored in a capacitor is:

$$
Q=C_LV
$$

Capacitor current:

$$
I=C_L\frac{dV_{out}}{dt}
$$

For approximately constant charging or discharging current:

$$
t\approx\frac{C_L\Delta V}{I}
$$

Increasing load capacitance increases charging and discharging time.

### 8.4 Transient Simulation Netlist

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
.tran 1p 10n 0 1p

.control
run
plot v(out) v(in)
.endc

.end
```

### 8.5 Run the Simulation

```bash
ngspice spice/inverter_tran.spice
```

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

Input frequency:

$$
f=\frac{1}{T}
$$

$$
\boxed{f=\frac{1}{4\times10^{-9}}=250\text{ MHz}}
$$

The transient simulation runs for 10 ns with a maximum time step of 1 ps.

### 8.6 Waveform Behaviour

| Input Transition | Output Transition | Operation |
|---|---|---|
| LOW → HIGH | HIGH → LOW | Discharging |
| HIGH → LOW | LOW → HIGH | Charging |

**Observations:**

- Output switches between approximately 0 V and 1.8 V.
- Output follows the inverse of the input.
- Output transitions occur after finite propagation delays.
- Load capacitance affects switching speed.
- Transistor drive strengths determine charging and discharging capability.

---

## 9. Rise Time, Fall Time and Propagation Delay

Rise time, fall time and propagation delay are important parameters used to evaluate the switching performance of a digital circuit.

### 9.1 Rise Time

Rise time is the time taken by the output voltage to increase from 10% to 90% of its final value.

For \(V_{DD}=1.8\text{ V}\):

$$
V_{10\%}=0.1\times1.8=0.18\text{ V}
$$

$$
V_{90\%}=0.9\times1.8=1.62\text{ V}
$$

$$
\boxed{t_r=t_{90\%}-t_{10\%}}
$$

For a first-order RC response:

$$
t_r\approx2.2R_pC_L
$$

### 9.2 Fall Time

Fall time is the time taken by the output voltage to decrease from 90% to 10% of its initial value.

$$
\boxed{t_f=t_{10\%}-t_{90\%}}
$$

For a first-order RC response:

$$
t_f\approx2.2R_nC_L
$$

### 9.3 Propagation Delay

Propagation delay is measured using the 50% supply-voltage reference.

$$
V_{50\%}=\frac{V_{DD}}{2}
$$

For a 1.8 V supply:

$$
\boxed{V_{50\%}=0.9\text{ V}}
$$

**High-to-low propagation delay:**

$$
\boxed{
t_{pHL}=
t_{\text{out, falling}}-
t_{\text{in, rising}}
}
$$

Approximate RC expression:

$$
t_{pHL}\approx0.69R_nC_L
$$

**Low-to-high propagation delay:**

$$
\boxed{
t_{pLH}=
t_{\text{out, rising}}-
t_{\text{in, falling}}
}
$$

Approximate RC expression:

$$
t_{pLH}\approx0.69R_pC_L
$$

### 9.4 Average Propagation Delay

$$
\boxed{
t_p=\frac{t_{pHL}+t_{pLH}}{2}
}
$$

### 9.5 Delay Estimated from the SKY130 Waveform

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

*Note: These delay values are visual estimates from the waveform, not precision measurements.*

### 9.6 Accurate Measurement Using Ngspice

The following commands can be used to measure timing parameters from the transient waveform:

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

### 9.7 Connection to Clock Buffer Design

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

## 10. Results, Conclusion and References

### 10.1 Summary of SKY130 Simulation Results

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

### 10.2 Simulation Waveforms

**DC Analysis – CMOS Inverter VTC**

<img width="1917" alt="CMOS inverter DC analysis waveform" src="https://github.com/user-attachments/assets/345f5615-1d92-4f20-aa43-982443bdce94" />

**Transient Analysis – Input and Output Waveforms**

<img width="1917" alt="CMOS inverter transient analysis waveform" src="https://github.com/user-attachments/assets/2f156d6a-8031-4d43-8a17-d8a0dbbbc073" />

### 10.3 Key Learnings

- Understood NMOS and PMOS operation as voltage-controlled switches.
- Studied CMOS inverter operation and its truth table.
- Analysed the Voltage Transfer Characteristic.
- Understood the five operating regions of a CMOS inverter.
- Studied switching threshold and transistor sizing.
- Performed DC simulation using the SKY130 PDK.
- Performed transient simulation using a pulse input.
- Understood load-capacitance charging and discharging.
- Analysed rise time, fall time and propagation delay.
- Studied the relationship between inverter sizing and clock buffer design.

### 10.4 Conclusion

Day 03 focused on the static and dynamic characteristics of a CMOS inverter through theoretical analysis and practical SPICE simulations using the SKY130 PDK.

The DC simulation demonstrated the inverter VTC and produced an approximate switching threshold of 0.88 V for a 1.8 V supply. The transistor sizing study showed how relative PMOS and NMOS drive strengths influence switching characteristics. The transient simulation demonstrated load-capacitance charging and discharging, along with finite propagation delays.

These concepts provide a foundation for understanding CMOS standard-cell behaviour, transistor sizing, timing characteristics and clock buffer design in VLSI.

### References

1. VSD – CMOS Circuit Design and SPICE Simulations using SKY130.
2. [SkyWater SKY130 Process Design Kit](https://github.com/google/skywater-pdk).
3. [Ngspice Circuit Simulator Documentation](https://ngspice.sourceforge.io/docs.html).
