# CMOS and SPICE — Day 03
## CMOS Inverter Characteristics, Switching Threshold and Transient Analysis

**Course:** CMOS Circuit Design and SPICE Simulations using SKY130  
**Technology:** SkyWater SKY130 PDK  
**Simulator:** Ngspice  
**Process Corner:** TT (Typical-Typical)  
**Temperature:** 27 °C

---

## 1. Introduction

Day 03 focuses on understanding the static and dynamic characteristics of a CMOS inverter through theoretical analysis and practical SPICE simulations.

A CMOS inverter is a fundamental building block of digital integrated circuits. It consists of complementary PMOS and NMOS transistors that produce an output logically opposite to the applied input.

The main objective is to understand the Voltage Transfer Characteristic (VTC), switching threshold voltage, transistor sizing, operating regions, and propagation delay.

Practical experiments are performed using the SKY130 Process Design Kit (PDK) and Ngspice.

### Topics Covered

- MOSFET operation as a voltage-controlled switch.
- CMOS inverter structure and operation.
- Voltage Transfer Characteristics (VTC).
- Five operating regions of a CMOS inverter.
- Switching threshold voltage (\(V_M\)).
- Analytical derivation of switching threshold.
- Effect of PMOS and NMOS sizing.
- DC sweep and transient simulation.
- Rise time, fall time and propagation delay.
- CMOS inverter applications in clock networks.

---

## 2. MOSFET as a Switch and CMOS Inverter Operation

A MOSFET can be modelled as a voltage-controlled switch whose conducting state depends on the gate-to-source voltage.

### 2.1 NMOS Transistor

- ON condition: \(V_{GS} > V_{Tn}\)
- OFF condition: \(V_{GS} < V_{Tn}\)

When ON, the NMOS provides a conducting path towards ground.

### 2.2 PMOS Transistor

- ON condition: \(V_{SG} > |V_{Tp}|\)
- OFF condition: \(V_{SG} < |V_{Tp}|\)

When ON, the PMOS provides a conducting path towards the supply voltage.

### 2.3 CMOS Inverter Structure

A CMOS inverter consists of:

- PMOS connected between VDD and the output.
- NMOS connected between the output and ground.
- Both gate terminals connected to the common input.
- Both drain terminals connected to the output.
- Load capacitance connected between output and ground.

### Inverter Operation

| Input | PMOS | NMOS | Output |
|---|---|---|---|
| LOW (0) | ON | OFF | HIGH (1) |
| HIGH (1) | OFF | ON | LOW (0) |

When the input is LOW, the PMOS charges the output towards VDD.

When the input is HIGH, the NMOS discharges the output towards ground.

The CMOS inverter therefore performs the logical NOT operation.

---

## 3. Voltage Transfer Characteristics (VTC)

The Voltage Transfer Characteristic represents the steady-state relationship between input and output voltages.

\[
V_{out}=f(V_{in})
\]

The VTC is obtained by sweeping the input voltage from 0 V to VDD and recording the corresponding output voltage.

### 3.1 Three Broad Regions of the VTC

1. **Output HIGH region:** NMOS is OFF and PMOS is ON.
2. **Transition region:** Both transistors conduct and the output voltage decreases rapidly.
3. **Output LOW region:** PMOS is OFF and NMOS is ON.

### 3.2 Terminal Voltage Relationships

For NMOS:

\[
V_{GS,n}=V_{in}
\]

\[
V_{DS,n}=V_{out}
\]

For PMOS:

\[
V_{SG,p}=V_{DD}-V_{in}
\]

\[
V_{SD,p}=V_{DD}-V_{out}
\]

At steady state, the magnitudes of the PMOS and NMOS currents balance:

\[
I_{DSp}+I_{DSn}=0
\]

### 3.3 Five Operating Regions

| Region | NMOS | PMOS | Behaviour |
|---|---|---|---|
| 1 | Cut-off | Linear | Output HIGH |
| 2 | Saturation | Linear | Output starts decreasing |
| 3 | Saturation | Saturation | Rapid transition |
| 4 | Linear | Saturation | Output approaches LOW |
| 5 | Linear | Cut-off | Output LOW |

**Region 1:** NMOS is OFF and PMOS pulls the output towards VDD.

**Region 2:** NMOS begins conducting and the output starts decreasing.

**Region 3:** Both transistors conduct in saturation, producing a steep switching transition.

**Region 4:** NMOS becomes stronger and the output approaches ground.

**Region 5:** PMOS is OFF and NMOS pulls the output towards ground.

---

## 4. Switching Threshold Voltage (\(V_M\))

The switching threshold is the input voltage at which the input and output voltages are equal.

\[
\boxed{V_{in}=V_{out}=V_M}
\]

It can be identified graphically from the intersection of the VTC curve and the reference line:

\[
V_{out}=V_{in}
\]

For an approximately symmetric inverter:

\[
V_M\approx\frac{V_{DD}}{2}
\]

For a 1.8 V supply:

\[
V_M\approx\frac{1.8}{2}=0.9\,V
\]

### Threshold Voltage vs Switching Threshold

| Parameter | MOSFET Threshold | Inverter Switching Threshold |
|---|---|---|
| Symbol | \(V_T\) | \(V_M\) |
| Applies to | Individual MOSFET | CMOS inverter |
| Meaning | Gate voltage associated with device conduction | Input voltage where input equals output |
| Depends on | Device and process parameters | Relative NMOS and PMOS drive strengths |
| Obtained from | \(I_D-V_{GS}\) characteristics | VTC |

---

## 5. Analytical Derivation of Switching Threshold

At the switching threshold:

\[
V_{in}=V_{out}=V_M
\]

Under DC conditions, the load capacitor draws no current. Applying current balance at the output node:

\[
\boxed{I_{DSp}+I_{DSn}=0}
\]

Therefore:

\[
|I_{DSp}|=I_{DSn}
\]

### 5.1 Velocity-Saturation Current Model

Using the simplified velocity-saturation drain current equation:

\[
I_D=K\left[(V_{GS}-V_T)V_{DSAT}
-\frac{V_{DSAT}^{2}}{2}\right]
\]

Define the gain factors:

\[
K_n=\mu_n C_{ox}\left(\frac{W_n}{L_n}\right)
\]

\[
K_p=\mu_p C_{ox}\left(\frac{W_p}{L_p}\right)
\]

### 5.2 NMOS Current

At the switching threshold:

\[
V_{GS,n}=V_M
\]

Therefore:

\[
I_{DSn}=K_n
\left[(V_M-V_{Tn})V_{DSATn}
-\frac{V_{DSATn}^{2}}{2}\right]
\]

### 5.3 PMOS Current

Using positive magnitudes:

\[
V_{SG,p}=V_{DD}-V_M
\]

\[
|I_{DSp}|=K_p
\left[(V_{DD}-V_M-|V_{Tp}|)|V_{DSATp}|
-\frac{|V_{DSATp}|^2}{2}\right]
\]

### 5.4 Equating the Currents

\[
K_nV_{DSATn}
\left(V_M-V_{Tn}-\frac{V_{DSATn}}{2}\right)
\]

\[
=
K_p|V_{DSATp}|
\left(V_{DD}-V_M-|V_{Tp}|
-\frac{|V_{DSATp}|}{2}\right)
\]

Define the relative drive strength:

\[
R=\frac{K_p|V_{DSATp}|}{K_nV_{DSATn}}
\]

Rearranging:

\[
\boxed{
V_M=
\frac{
V_{Tn}+\frac{V_{DSATn}}{2}
+R\left(V_{DD}-|V_{Tp}|-\frac{|V_{DSATp}|}{2}\right)
}{1+R}
}
\]

When the threshold and saturation-voltage offsets are neglected:

\[
\boxed{V_M\approx\frac{RV_{DD}}{1+R}}
\]

For balanced drive strength, \(R=1\):

\[
\boxed{V_M\approx\frac{V_{DD}}{2}}
\]

This simplified equation demonstrates how the relative PMOS and NMOS strengths influence the inverter switching threshold.

---

## 6. Effect of PMOS and NMOS Transistor Sizing

The transistor aspect ratio determines the drive strength of a MOSFET.

\[
\boxed{\text{Aspect Ratio}=\frac{W}{L}}
\]

Where:

- \(W\): Transistor channel width.
- \(L\): Transistor channel length.

### 6.1 Why Is the PMOS Made Wider?

Electron mobility is generally higher than hole mobility:

\[
\mu_n>\mu_p
\]

For equal transistor dimensions, the NMOS generally has stronger drive capability.

Increasing PMOS width compensates for its lower carrier mobility and strengthens the pull-up network.

### 6.2 Effect of Increasing PMOS Width

- Pull-up strength increases.
- Output charging becomes faster.
- Output rising delay generally decreases.
- Switching threshold shifts towards a higher input voltage.
- Fall delay may increase relative to the pull-up improvement.

Similarly, increasing NMOS width strengthens the pull-down network and generally reduces output falling delay.

### 6.3 Theoretical Sizing Comparison

The following values belong to the 2.5 V lecture reference configuration.

| PMOS Sizing | NMOS W/L | PMOS W/L | Rise Delay | Fall Delay | \(V_M\) |
|---|---:|---:|---:|---:|---:|
| 1× | 1.5 | 1.5 | 148 ps | 71 ps | 0.99 V |
| 2× | 1.5 | 3.0 | 80 ps | 76 ps | 1.20 V |
| 3× | 1.5 | 4.5 | 57 ps | 80 ps | 1.25 V |
| 4× | 1.5 | 6.0 | 45 ps | 84 ps | 1.35 V |
| 5× | 1.5 | 7.5 | 37 ps | 88 ps | 1.40 V |

For the 2× configuration:

\[
W_n=0.375\,\mu m
\]

\[
W_p=0.750\,\mu m
\]

The rise and fall delays are approximately balanced:

\[
t_{rise}=80\,ps
\]

\[
t_{fall}=76\,ps
\]

### 6.4 Why Not Increase PMOS Width Indefinitely?

Increasing transistor width also increases:

- Transistor area.
- Gate capacitance.
- Diffusion capacitance.
- Load on the preceding logic stage.
- Dynamic power consumption.

Therefore, transistor sizing involves balancing speed, power, area and switching characteristics.

---

## 7. Practical Experiment 1 — CMOS Inverter DC Analysis Using SKY130

### Objective

To design a CMOS inverter using SKY130 transistor models and perform DC sweep analysis to obtain its Voltage Transfer Characteristic.

### 7.1 Circuit Configuration

| Parameter | Value |
|---|---:|
| Simulator | Ngspice |
| Process corner | TT |
| Temperature | 27 °C |
| Supply voltage | 1.8 V |
| PMOS width | 0.84 µm |
| NMOS width | 0.36 µm |
| Channel length | 0.15 µm |
| Load capacitance | 50 fF |
| DC sweep range | 0–1.8 V |
| Sweep step | 0.01 V |

### 7.2 Aspect Ratio Calculation

For NMOS:

\[
\frac{W_n}{L_n}=\frac{0.36}{0.15}=2.4
\]

For PMOS:

\[
\frac{W_p}{L_p}=\frac{0.84}{0.15}=5.6
\]

PMOS-to-NMOS width ratio:

\[
\frac{W_p}{W_n}=\frac{0.84}{0.36}
\]

\[
\boxed{\frac{W_p}{W_n}\approx2.33}
\]

### 7.3 DC SPICE Netlist

**Simulation file:** `inverter_dc.spice`

```spice
* CMOS Inverter DC Analysis

.temp 27

* SKY130 Technology Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* PMOS and NMOS
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

* Load Capacitance
Cload out 0 50fF

* Voltage Sources
Vdd vdd 0 1.8V
Vin in 0 1.8V

* DC Analysis
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
plot out vs in
.endc

.end
```

### 7.4 Running the DC Simulation

Navigate to the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

Run the simulation:

```bash
ngspice inverter_dc.spice
```

Plot the Voltage Transfer Characteristic:

```spice
plot out vs in
```

### 7.5 DC Sweep Calculation

The input is swept from 0 V to 1.8 V in increments of 0.01 V.

\[
N=\frac{1.8-0}{0.01}+1
\]

\[
\boxed{N=181\text{ points}}
\]

### 7.6 DC Simulation Results

**CMOS Inverter Voltage Transfer Characteristic**

![CMOS Inverter VTC](screenshots/02_cmos_inverter_vtc_plot.png)

*Figure 1: Ngspice DC simulation showing the CMOS inverter Voltage Transfer Characteristic.*

Observations:

- At low input voltage, the output remains near 1.8 V.
- As input voltage increases, the output decreases.
- The transition region occurs approximately between 0.8 V and 1.0 V.
- At high input voltage, the output approaches ground.
- The switching threshold is approximately 0.88 V.

\[
\boxed{V_M\approx0.88\,V}
\]

Comparison with the ideal midpoint:

\[
V_{DD}/2=1.8/2=0.9\,V
\]

\[
\Delta V_M=0.90-0.88=0.02\,V
\]

The observed switching threshold is approximately 20 mV below the supply midpoint.

---

## 8. Dynamic Behaviour of CMOS Inverter

Dynamic analysis studies how the output voltage changes with time when a time-varying input is applied.

The load capacitance requires a finite amount of time to charge and discharge, resulting in non-zero transition times.

### 8.1 Charging the Load Capacitance

When the input changes from HIGH to LOW:

- PMOS turns ON.
- NMOS turns OFF.
- Load capacitance charges through the PMOS.

Using a first-order RC approximation:

\[
V_{out}(t)=V_{DD}
\left(1-e^{-t/(R_pC_L)}\right)
\]

\[
\tau_p=R_pC_L
\]

### 8.2 Discharging the Load Capacitance

When the input changes from LOW to HIGH:

- NMOS turns ON.
- PMOS turns OFF.
- Load capacitance discharges through the NMOS.

\[
V_{out}(t)=V_{DD}e^{-t/(R_nC_L)}
\]

\[
\tau_n=R_nC_L
\]

### 8.3 Effect of Load Capacitance

\[
Q=C_LV_{DD}
\]

\[
I=C_L\frac{dV_{out}}{dt}
\]

For approximately constant current:

\[
t\approx\frac{C_L\Delta V}{I}
\]

A larger load capacitance increases the time required for charging and discharging, thereby increasing propagation delay.

---

## 9. Practical Experiment 2 — CMOS Inverter Transient Analysis Using SKY130

### Objective

To perform transient simulation of the CMOS inverter and observe its input and output waveforms.

### 9.1 Input Pulse Configuration

The DC input source is replaced with a pulse source.

```spice
PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)
```

| Parameter | Value |
|---|---:|
| Initial voltage | 0 V |
| Pulse voltage | 1.8 V |
| Delay time | 0 ns |
| Rise time | 0.1 ns |
| Fall time | 0.1 ns |
| Pulse width | 2 ns |
| Period | 4 ns |

Input frequency:

\[
f=\frac{1}{T}
\]

\[
f=\frac{1}{4\times10^{-9}}
\]

\[
\boxed{f=250\,MHz}
\]

### 9.2 Transient SPICE Netlist

**Simulation file:** `inverter_tran.spice`

```spice
* CMOS Inverter Transient Analysis

.temp 27

* SKY130 Technology Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* PMOS and NMOS
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

* Load Capacitance
Cload out 0 50fF

* Supply Voltage
Vdd vdd 0 1.8V

* Input Pulse
Vin in 0 PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)

* Transient Analysis
.tran 1n 10n

.control
run
plot v(out) v(in)
.endc

.end
```

### 9.3 Running the Transient Simulation

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

```bash
ngspice inverter_tran.spice
```

Plot the input and output waveforms:

```spice
plot v(out) v(in)
```

### 9.4 Transient Simulation Results

**CMOS Inverter Transient Response**

![CMOS Inverter Transient Response](screenshots/04_cmos_inverter_tran_plot.png)

*Figure 2: Ngspice transient waveform showing the input pulse and inverted output response across the 50 fF load.*

Observations:

- When the input changes from LOW to HIGH, the output changes from HIGH to LOW.
- When the input changes from HIGH to LOW, the output changes from LOW to HIGH.
- The output waveform is the logical inverse of the input.
- Output transitions are not instantaneous.
- Load capacitance influences charging and discharging time.
- PMOS and NMOS drive strengths influence rise and fall characteristics.

---

## 10. Rise Time, Fall Time and Propagation Delay

### 10.1 Rise Time

Rise time is the time taken by the output to increase from 10% to 90% of its final value.

For a 1.8 V supply:

\[
V_{10\%}=0.18\,V
\]

\[
V_{90\%}=1.62\,V
\]

\[
\boxed{t_r=t_{90\%}-t_{10\%}}
\]

### 10.2 Fall Time

Fall time is the time taken by the output to decrease from 90% to 10%.

\[
\boxed{t_f=t_{10\%}-t_{90\%}}
\]

For a first-order RC approximation:

\[
t_r\approx2.2R_pC_L
\]

\[
t_f\approx2.2R_nC_L
\]

### 10.3 Propagation Delay

Propagation delay is the time difference between the input transition and the corresponding output transition.

For a 1.8 V supply:

\[
V_{50\%}=\frac{V_{DD}}{2}=0.9\,V
\]

**High-to-Low Propagation Delay**

\[
t_{pHL}=t_{out,fall}-t_{in,rise}
\]

**Low-to-High Propagation Delay**

\[
t_{pLH}=t_{out,rise}-t_{in,fall}
\]

Average propagation delay:

\[
\boxed{t_p=\frac{t_{pHL}+t_{pLH}}{2}}
\]

### 10.4 Approximate SKY130 Delay Results

The following values are visual estimates from the transient waveform.

| Parameter | Estimated Delay |
|---|---:|
| \(t_{pHL}\) | 290 ps |
| \(t_{pLH}\) | 340 ps |
| Average propagation delay | 315 ps |

\[
t_p=\frac{290+340}{2}
\]

\[
\boxed{t_p\approx315\,ps}
\]

These values are approximate waveform-based observations, not precision measurements.

---

## 11. CMOS Inverter Applications in Clock Networks

CMOS inverters and buffers are important components in digital clock distribution networks.

Balanced rise and fall delays help maintain the clock waveform and reduce duty-cycle distortion.

### Importance in Physical Design

- Clock buffers distribute clock signals to sequential elements.
- Balanced transitions help maintain clock pulse width.
- Transistor sizing influences clock transition characteristics.
- Buffer sizing affects delay, drive strength and capacitive loading.
- Clock Tree Synthesis (CTS) constructs the clock distribution network.

The relationship between transistor sizing and switching characteristics provides a foundation for understanding standard-cell design and clock buffer optimisation.

---

## 12. Summary of Practical Results

| Parameter | Result |
|---|---:|
| Technology | SKY130 |
| Process corner | TT |
| Temperature | 27 °C |
| Supply voltage | 1.8 V |
| NMOS width | 0.36 µm |
| PMOS width | 0.84 µm |
| Channel length | 0.15 µm |
| NMOS W/L | 2.4 |
| PMOS W/L | 5.6 |
| PMOS/NMOS width ratio | 2.33 |
| Load capacitance | 50 fF |
| DC sweep points | 181 |
| Switching threshold | ≈ 0.88 V |
| Input pulse period | 4 ns |
| Input frequency | 250 MHz |
| Transient duration | 10 ns |
| Estimated \(t_{pHL}\) | 290 ps |
| Estimated \(t_{pLH}\) | 340 ps |
| Estimated average delay | 315 ps |

---

## 13. Key Learnings

- Understood CMOS inverter structure and complementary transistor operation.
- Studied MOSFETs as voltage-controlled switches.
- Analysed the Voltage Transfer Characteristic.
- Understood the five operating regions of a CMOS inverter.
- Studied switching threshold voltage and transistor current balance.
- Derived the switching threshold using a velocity-saturation model.
- Analysed the effect of PMOS and NMOS sizing on inverter behaviour.
- Performed DC sweep analysis using Ngspice.
- Generated the CMOS inverter VTC using SKY130 transistor models.
- Performed transient simulation using a periodic pulse input.
- Studied load capacitance charging and discharging.
- Understood rise time, fall time and propagation delay.
- Connected transistor sizing with clock buffer design and clock distribution.

---

## 14. Conclusion

Day 03 established an understanding of CMOS inverter static and dynamic behaviour through theoretical analysis and practical SPICE simulations.

The DC analysis demonstrated the Voltage Transfer Characteristic and identified a switching threshold of approximately 0.88 V for the selected SKY130 inverter configuration with a 1.8 V supply.

The theoretical sizing study demonstrated how increasing PMOS width strengthens the pull-up network, shifts the switching threshold and influences rise and fall delays.

The transient analysis verified the complementary switching behaviour of the CMOS inverter and demonstrated how transistor drive strength and load capacitance influence propagation delay.

These concepts form an important foundation for understanding transistor-level CMOS design, standard-cell characteristics and timing behaviour in VLSI design.

---

## 15. References

1. VSD – CMOS Circuit Design and SPICE Simulations using SKY130.
2. SkyWater SKY130 Process Design Kit (PDK).
3. Ngspice Circuit Simulator Documentation.
4. CMOS Inverter Switching Characteristics and Transistor Sizing – VSD Workshop Notes.

---

**Day 03 Complete — CMOS Inverter VTC, Switching Threshold and Transient Analysis**
