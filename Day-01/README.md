
# Day 01 – NMOS Fundamentals and SPICE Simulation Using SKY130

**Course:** CMOS Circuit Design and SPICE Simulations using SKY130  
**Learning Track:** VSDIAT  
**Module:** Day 01 – NMOS Characteristics and Introduction to Ngspice  
**Technology:** SkyWater SKY130  
**Device:** `sky130_fd_pr__nfet_01v8`  
**Simulation Tool:** Ngspice  

---

## 1. Introduction

Day 01 focused on understanding NMOS transistor fundamentals and performing transistor-level DC simulation using the SKY130 Process Design Kit (PDK) and Ngspice.

CMOS circuits are built using NMOS and PMOS transistors. Understanding transistor operation, threshold voltage, drain current characteristics, and operating regions is essential for CMOS circuit design and standard-cell characterization.

The practical exercise involved exploring the SKY130 transistor model files, preparing a SPICE testbench, and simulating the NMOS drain current versus drain-to-source voltage characteristics.

### Objectives

- Understand the physical structure and operation of an NMOS transistor.
- Study threshold voltage and channel formation.
- Understand the body effect.
- Derive the NMOS drain current equations.
- Analyze linear and saturation operating regions.
- Explore SKY130 PDK model files.
- Prepare and execute an NMOS SPICE testbench.
- Generate and analyze ID–VDS characteristics using Ngspice.

---

## 2. NMOS Transistor Structure

An NMOS transistor is a four-terminal semiconductor device consisting of:

| Terminal | Description |
|---|---|
| Gate (G) | Controls channel formation |
| Drain (D) | Drain-current terminal |
| Source (S) | Source-current terminal |
| Body/Bulk (B) | Semiconductor substrate connection |

The basic NMOS structure consists of a p-type substrate, two heavily doped n+ regions forming the source and drain, a thin gate oxide, and a gate electrode.

When a sufficient positive voltage is applied between the gate and source, an inversion channel forms beneath the gate oxide, allowing current to flow between the drain and source.

---

## 3. Threshold Voltage and Channel Formation

Threshold voltage (\(V_T\)) is the gate-to-source voltage at which a strong inversion channel forms beneath the gate.

As the gate-to-source voltage increases:

1. Holes are repelled from the semiconductor surface.
2. A depletion region develops beneath the gate.
3. Electrons accumulate near the oxide-semiconductor interface.
4. Strong inversion occurs, forming a conducting n-type channel.

The NMOS operating condition is determined by the relationship between \(V_{GS}\) and \(V_T\).

- **Cutoff:** \(V_{GS} < V_T\)
- **Channel formation:** \(V_{GS} > V_T\)

### 3.1 Body Effect

The body effect occurs when the source-to-body voltage changes the threshold voltage of a MOS transistor.

For an NMOS transistor, increasing the reverse body bias \(V_{SB}\) increases the threshold voltage.

The body-effect equation is:

\[
V_T = V_{T0}+\gamma
\left[
\sqrt{2\phi_F+V_{SB}}-\sqrt{2\phi_F}
\right]
\]

Where:

- \(V_{T0}\) – Threshold voltage at zero body bias.
- \(\gamma\) – Body-effect coefficient.
- \(\phi_F\) – Fermi potential.
- \(V_{SB}\) – Source-to-body voltage.

**Observation:** A higher source-to-body reverse bias requires a higher gate voltage to establish strong inversion.

---

## 4. NMOS Drain Current Characteristics

The drain current of an NMOS transistor depends on:

- Gate-to-source voltage (\(V_{GS}\))
- Drain-to-source voltage (\(V_{DS}\))
- Threshold voltage (\(V_T\))
- Carrier mobility (\(\mu_n\))
- Gate oxide capacitance (\(C_{ox}\))
- Transistor dimensions (\(W/L\))

Define the transconductance parameter:

\[
k_n = \mu_n C_{ox}\frac{W}{L}
\]

The drain current is described using different operating-region equations.

### 4.1 Cutoff Region

Condition:

\[
V_{GS} < V_T
\]

The inversion channel is not formed, and the ideal drain current is approximately zero.

\[
I_D \approx 0
\]

### 4.2 Linear (Triode/Resistive) Region

Conditions:

\[
V_{GS} > V_T
\]

\[
0 \leq V_{DS} < V_{GS}-V_T
\]

Drain current:

\[
I_D =
k_n\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^{2}}{2}
\right]
\]

For small \(V_{DS}\):

\[
I_D \approx k_n(V_{GS}-V_T)V_{DS}
\]

In this region, the NMOS behaves approximately like a voltage-controlled resistor.

### 4.3 Saturation Region

Saturation begins at the pinch-off boundary:

\[
V_{DS}=V_{GS}-V_T
\]

Condition:

\[
V_{DS}\geq V_{GS}-V_T
\]

The ideal long-channel saturation current is:

\[
I_{D,sat} =
\frac{k_n}{2}(V_{GS}-V_T)^2
\]

In the ideal model, the saturation current is independent of \(V_{DS}\).

### 4.4 Channel-Length Modulation

In practical MOS transistors, the drain current can increase slightly with \(V_{DS}\), even in saturation.

This occurs because increasing \(V_{DS}\) reduces the effective channel length.

A commonly used approximate model is:

\[
I_D =
\frac{k_n}{2}(V_{GS}-V_T)^2
(1+\lambda V_{DS})
\]

Where:

- \(\lambda\) – Channel-length modulation parameter.

This explains the slight positive slope observed in practical saturation-region characteristics.

---

## 5. Introduction to SPICE

SPICE stands for Simulation Program with Integrated Circuit Emphasis.

It is used to simulate and analyze electrical circuits at the transistor level.

SPICE simulations can be used to study:

- Voltage and current characteristics.
- Transistor operating regions.
- DC and transient behavior.
- Switching characteristics.
- Propagation delay.
- Rise and fall transition times.

A transistor-level SPICE simulation generally requires:

1. Technology model files.
2. Circuit netlist.
3. Simulation commands.

SPICE simulations are also important in standard-cell characterization. Characterization results are used to generate timing libraries, which are subsequently used in Static Timing Analysis (STA).

---

## 6. Exploring the SKY130 PDK

The practical exercise used the open-source SkyWater SKY130 PDK.

The transistor model explored in this exercise was:

`sky130_fd_pr__nfet_01v8`

### 6.1 Clone the Workshop Repository

```bash
cd ~

git clone https://github.com/kunalg123/sky130CircuitDesignWorkshop.git

cd sky130CircuitDesignWorkshop/design/

ls
```

### 6.2 Explore the NMOS Model Files

```bash
cd sky130_fd_pr/cells/nfet_01v8/

ls

less sky130_fd_pr__nfet_01v8__tt.pm3.spice

less sky130_fd_pr__nfet_01v8__tt.corner.spice
```

### 6.3 Explore the Model Library

```bash
cd ../../models/

ls

less sky130.lib.spice

less all.spice
```

The model files contain the device model definitions and parameters required for transistor-level simulation.

The `tt` designation represents the Typical-Typical process corner.

The SKY130 PDK provides process-specific device models that allow Ngspice to simulate transistor behavior using technology-dependent parameters.

---

## 7. NMOS SPICE Testbench

The practical experiment involved simulating the drain current versus drain-to-source voltage characteristics of an NMOS transistor.

### 7.1 Simulation Parameters

| Parameter | Value |
|---|---|
| Device model | `sky130_fd_pr__nfet_01v8` |
| Width (W) | 5 |
| Length (L) | 2 |
| Process corner | Typical-Typical (TT) |
| Temperature | 27 °C |
| Drain voltage sweep | 0 V to 1.8 V |
| Drain voltage step | 0.1 V |
| Gate voltage sweep | 0 V to 1.8 V |
| Gate voltage step | 0.2 V |

### 7.2 Netlist

**File:** `day1_nfet_idvds_L2_W5.spice`

```spice
* Model Description
.param temp=27

* Include SKY130 model library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* NMOS transistor
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2

* Gate series resistor
R1 n1 in 55

* Voltage sources
Vdd vdd 0 1.8V
Vin in 0 1.8V

* Operating point analysis
.op

* DC sweep
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

### 7.3 Understanding the Netlist

| Netlist Element | Purpose |
|---|---|
| `.param temp=27` | Defines the temperature parameter. |
| `.lib` | Includes the SKY130 model library at the TT corner. |
| `XM1` | Instantiates the SKY130 NMOS device. |
| `R1` | Connects the gate input source to the transistor gate through a series resistor. |
| `Vdd` | Drain supply voltage source. |
| `Vin` | Gate input voltage source. |
| `.op` | Requests DC operating-point analysis. |
| `.dc` | Performs nested DC voltage sweeps. |
| `.control` | Starts the Ngspice control section. |
| `run` | Executes the simulation. |
| `.end` | Terminates the netlist. |

The MOSFET subcircuit terminal order used here is:

```text
Drain – Gate – Source – Bulk
```

For the transistor instance:

```spice
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
```

The drain is connected to `Vdd`, the gate to node `n1`, and both source and bulk are connected to ground.

### 7.4 Understanding the DC Sweep

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

This is a nested DC sweep.

- `Vdd` is swept from 0 V to 1.8 V in steps of 0.1 V.
- `Vin` is swept from 0 V to 1.8 V in steps of 0.2 V.

The resulting simulation generates a family of drain-current curves for different gate-voltage values.

---

## 8. Running the Ngspice Simulation

Run the simulation from the directory containing the netlist and the referenced SKY130 model files.

```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

Inside the Ngspice interactive prompt, plot the drain current:

```text
plot -vdd#branch
```

The negative sign is used to display the current with the conventional NMOS drain-current direction. Ngspice reports current through a voltage source according to its own sign convention.

### Simulation Output

The DC sweep produces the NMOS drain-current versus drain-to-source voltage (ID–VDS) characteristics.

The plot contains multiple curves corresponding to different gate-to-source voltage values.

**Expected plot characteristics:**

- Drain current increases with increasing drain voltage in the linear region.
- Drain current approaches saturation as the drain voltage increases.
- Higher gate voltage produces higher drain current.
- Practical saturation curves can show a slight positive slope due to channel-length modulation.

---

## 9. Simulation Results and Observations

### 9.1 ID–VDS Characteristics

The simulated ID–VDS characteristics demonstrate the relationship between drain current and drain-to-source voltage for different gate-voltage values.

### 9.2 Key Observations

**1. Linear Region**

At low drain-to-source voltage, drain current increases approximately linearly with \(V_{DS}\).

**2. Saturation Region**

As \(V_{DS}\) approaches and exceeds the overdrive voltage, the transistor enters saturation.

**3. Effect of Gate Voltage**

Increasing \(V_{GS}\) increases the drain current because a stronger inversion channel is formed.

**4. Channel-Length Modulation**

A slight increase in drain current with increasing \(V_{DS}\) can be observed in the practical saturation region.

> The observations above describe the expected transistor behavior. The actual simulation plots should be checked to confirm the behavior in the generated results.

---

## 10. Key Learnings

Through this Day 01 exercise, I studied:

- The four-terminal structure of an NMOS transistor.
- Threshold voltage and inversion-channel formation.
- The effect of body bias on threshold voltage.
- NMOS drain-current equations.
- Cutoff, linear, and saturation operating regions.
- Pinch-off and channel-length modulation.
- The organization of SKY130 PDK model files.
- SPICE netlist structure and device instantiation.
- DC voltage sweeps using Ngspice.
- Generation and interpretation of NMOS ID–VDS characteristics.

---

## 11. Important Equations – Quick Reference

| Parameter | Equation |
|---|---|
| Overdrive voltage | \(V_{OV}=V_{GS}-V_T\) |
| Body effect | \(V_T=V_{T0}+\gamma[\sqrt{2\phi_F+V_{SB}}-\sqrt{2\phi_F}]\) |
| Transconductance parameter | \(k_n=\mu_n C_{ox}(W/L)\) |
| Linear-region current | \(I_D=k_n[(V_{GS}-V_T)V_{DS}-V_{DS}^2/2]\) |
| Saturation boundary | \(V_{DS}=V_{GS}-V_T\) |
| Ideal saturation current | \(I_{D,sat}=(k_n/2)(V_{GS}-V_T)^2\) |
| Channel-length modulation | \(I_D=(k_n/2)(V_{GS}-V_T)^2(1+\lambda V_{DS})\) |

---

## 12. Conclusion

Day 01 established the fundamental understanding of NMOS transistor operation and transistor-level circuit simulation.

The theoretical study of threshold voltage, body effect, drain-current equations, linear operation, saturation, and channel-length modulation was connected to a practical DC simulation using the SKY130 PDK and Ngspice.

The generated ID–VDS characteristics provide a practical understanding of how gate voltage and drain voltage influence NMOS drain current.

This experiment forms the foundation for further study of CMOS inverter characteristics, transistor-level circuit behavior, and standard-cell characterization.

---

### Tools and Technologies

`SKY130 PDK` · `Ngspice` · `SPICE` · `Linux` · `CMOS Circuit Design`

**Learning Track:** CMOS Circuit Design and SPICE Simulations using SKY130 – VSDIAT
