
# Day 01 – NMOS Fundamentals and SPICE Simulation Using SKY130

<p align="center">
  <b>CMOS Circuit Design and SPICE Simulations using SKY130</b><br>
  VSDIAT Learning Track
</p>

---

## 1. Introduction

Day 01 focused on understanding NMOS transistor fundamentals and performing transistor-level DC simulation using the **SkyWater SKY130 Process Design Kit (PDK)** and **Ngspice**.

CMOS circuits are constructed using NMOS and PMOS transistors. Understanding transistor operation, threshold voltage, drain-current characteristics, and operating regions is essential for CMOS circuit design, transistor-level analysis, and standard-cell characterization.

The practical exercise involved exploring SKY130 transistor model files, understanding the SPICE netlist structure, and simulating the drain current versus drain-to-source voltage characteristics of an NMOS transistor.

### Learning Objectives

- Understand the physical structure and operation of an NMOS transistor.
- Study threshold voltage and inversion-channel formation.
- Understand the body effect.
- Derive NMOS drain-current equations.
- Analyze cutoff, linear, and saturation operating regions.
- Understand channel-length modulation.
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

The basic NMOS structure consists of:

- A p-type semiconductor substrate.
- Two heavily doped n+ regions forming the source and drain.
- A thin gate oxide layer.
- A gate electrode.

When a sufficient positive voltage is applied between the gate and source, an inversion channel forms beneath the gate oxide. This channel allows current to flow between the drain and source.

---

## 3. Threshold Voltage and Channel Formation

The **threshold voltage (\(V_T\))** is the gate-to-source voltage at which a strong inversion channel forms beneath the gate oxide.

As the gate-to-source voltage increases:

1. Holes are repelled from the semiconductor surface.
2. A depletion region develops beneath the gate.
3. Electrons accumulate near the oxide-semiconductor interface.
4. Strong inversion occurs, forming a conducting n-type channel.

### 3.1 NMOS Operating Condition

**Cutoff condition:**

\[
\boxed{V_{GS} < V_T}
\]

The inversion channel is not formed, and the ideal drain current is approximately zero.

**Strong inversion condition:**

\[
\boxed{V_{GS} > V_T}
\]

A conducting channel can form beneath the gate oxide.

### 3.2 Body Effect

The body effect occurs when the source-to-body voltage changes the threshold voltage of a MOS transistor.

For an NMOS transistor, increasing the reverse body bias increases the threshold voltage.

**Body-effect equation:**

\[
\boxed{
V_T = V_{T0} +
\gamma
\left[
\sqrt{2\phi_F + V_{SB}}
-
\sqrt{2\phi_F}
\right]
}
\]

Where:

| Symbol | Meaning |
|---|---|
| \(V_T\) | Threshold voltage with body bias |
| \(V_{T0}\) | Threshold voltage at zero body bias |
| \(\gamma\) | Body-effect coefficient |
| \(\phi_F\) | Fermi potential |
| \(V_{SB}\) | Source-to-body voltage |

**Observation:** Increasing the source-to-body reverse bias increases the threshold voltage. Therefore, a higher gate voltage is required to establish strong inversion.

---

## 4. NMOS Drain Current Characteristics

The drain current of an NMOS transistor depends on:

- Gate-to-source voltage (\(V_{GS}\)).
- Drain-to-source voltage (\(V_{DS}\)).
- Threshold voltage (\(V_T\)).
- Electron mobility (\(\mu_n\)).
- Gate oxide capacitance (\(C_{ox}\)).
- Transistor width (\(W\)).
- Transistor length (\(L\)).

### 4.1 Overdrive Voltage

The overdrive voltage is the difference between gate-to-source voltage and threshold voltage.

\[
\boxed{
V_{OV} = V_{GS} - V_T
}
\]

### 4.2 Transconductance Parameter

The transconductance parameter is defined as:

\[
\boxed{
k_n = \mu_n C_{ox}\frac{W}{L}
}
\]

Where:

| Symbol | Meaning |
|---|---|
| \(\mu_n\) | Electron mobility |
| \(C_{ox}\) | Gate oxide capacitance per unit area |
| \(W\) | Channel width |
| \(L\) | Channel length |
| \(k_n\) | NMOS transconductance parameter |

### 4.3 Cutoff Region

**Condition:**

\[
\boxed{
V_{GS} < V_T
}
\]

**Ideal drain current:**

\[
\boxed{
I_D \approx 0
}
\]

The inversion channel is not formed, so the ideal transistor is in the OFF state.

### 4.4 Linear (Triode/Resistive) Region

**Conditions:**

\[
\boxed{
V_{GS} > V_T
}
\]

\[
\boxed{
0 \leq V_{DS} < V_{GS} - V_T
}
\]

**Drain-current equation:**

\[
\boxed{
I_D =
k_n
\left[
(V_{GS}-V_T)V_{DS}
-
\frac{V_{DS}^{2}}{2}
\right]
}
\]

For small drain-to-source voltage:

\[
\boxed{
I_D \approx k_n(V_{GS}-V_T)V_{DS}
}
\]

In this region, the NMOS behaves approximately like a voltage-controlled resistor.

### 4.5 Saturation Region

Saturation begins when the drain-to-source voltage reaches the overdrive voltage.

**Saturation boundary:**

\[
\boxed{
V_{DS} = V_{GS} - V_T
}
\]

**Saturation condition:**

\[
\boxed{
V_{DS} \geq V_{GS} - V_T
}
\]

**Ideal saturation drain current:**

\[
\boxed{
I_{D,sat} =
\frac{k_n}{2}(V_{GS}-V_T)^2
}
\]

In the ideal long-channel model, the drain current remains constant after the transistor enters saturation.

### 4.6 Channel-Length Modulation

In practical MOS transistors, the drain current increases slightly with drain-to-source voltage, even in saturation.

This occurs because increasing \(V_{DS}\) reduces the effective channel length.

The approximate drain-current equation including channel-length modulation is:

\[
\boxed{
I_D =
\frac{k_n}{2}(V_{GS}-V_T)^2
(1+\lambda V_{DS})
}
\]

Where:

\[
\boxed{
\lambda = \text{Channel-length modulation parameter}
}
\]

This effect explains the slight positive slope observed in practical saturation-region ID–VDS characteristics.

### 4.7 Summary of NMOS Operating Regions

| Region | Condition | Ideal Drain Current |
|---|---|---|
| Cutoff | \(V_{GS}<V_T\) | \(I_D \approx 0\) |
| Linear | \(V_{GS}>V_T,\ 0\leq V_{DS}<V_{GS}-V_T\) | \(k_n[(V_{GS}-V_T)V_{DS}-V_{DS}^2/2]\) |
| Saturation | \(V_{GS}>V_T,\ V_{DS}\geq V_{GS}-V_T\) | \(\frac{k_n}{2}(V_{GS}-V_T)^2\) |

*Note: These are ideal long-channel equations. Practical SKY130 transistor behavior is described by technology-specific device models and may differ from these equations.*

---

## 5. Introduction to SPICE

**SPICE** stands for Simulation Program with Integrated Circuit Emphasis.

It is used to simulate and analyze electrical circuits at the transistor level.

SPICE simulations help analyze:

- Voltage and current characteristics.
- Transistor operating regions.
- DC and transient behavior.
- Switching characteristics.
- Propagation delay.
- Rise and fall transition times.

A transistor-level SPICE simulation generally requires three important elements:

1. **Technology model files:** Define transistor and other device characteristics.
2. **Circuit netlist:** Describes circuit connections and component parameters.
3. **Simulation commands:** Specify the type of analysis to perform.

SPICE simulations are also used in standard-cell characterization. Characterization results are used to generate timing libraries, which are subsequently used in Static Timing Analysis (STA).

---

## 6. Exploring the SKY130 PDK

The practical experiment used the open-source **SkyWater SKY130 PDK**.

The NMOS device model explored was:

```text
sky130_fd_pr__nfet_01v8
```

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

The model files contain device definitions, model parameters, and library information required for transistor-level simulation.

The `tt` designation represents the **Typical-Typical (TT) process corner**.

The SKY130 PDK provides technology-specific transistor models that allow Ngspice to simulate transistor behavior.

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
| Temperature parameter | 27 °C |
| Drain voltage sweep | 0 V to 1.8 V |
| Drain voltage step | 0.1 V |
| Gate voltage sweep | 0 V to 1.8 V |
| Gate voltage step | 0.2 V |

### 7.2 SPICE Netlist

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

The MOSFET subcircuit terminal order used in the transistor instance is:

```text
Drain – Gate – Source – Bulk
```

For the transistor instance:

```spice
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
```

The connections are:

| Terminal | Connection |
|---|---|
| Drain | `Vdd` |
| Gate | `n1` |
| Source | Ground (`0`) |
| Bulk | Ground (`0`) |

The gate is connected to the input voltage source through the 55-ohm series resistor.

### 7.4 Understanding the DC Sweep

The following command performs the nested DC sweep:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

The sweep parameters are:

**Drain voltage sweep:**

\[
\boxed{
V_{DS}: 0\text{ V} \rightarrow 1.8\text{ V}
}
\]

Step size:

\[
\boxed{
\Delta V_{DS}=0.1\text{ V}
}
\]

**Gate input voltage sweep:**

\[
\boxed{
V_{in}: 0\text{ V} \rightarrow 1.8\text{ V}
}
\]

Step size:

\[
\boxed{
\Delta V_{in}=0.2\text{ V}
}
\]

The nested sweep evaluates the circuit for combinations of the two source voltages and produces the data needed to study the NMOS characteristics.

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

### Simulation Workflow

```text
SKY130 PDK Model Files
          |
          v
     SPICE Netlist
          |
          v
    Ngspice Simulation
          |
          v
       DC Sweep
          |
          v
     Current Plot
          |
          v
   ID–VDS Analysis
```

---

## 9. Simulation Results and Observations

### 9.1 NMOS ID–VDS Characteristics

The DC sweep generates drain-current characteristics for different gate input voltage values.

The ID–VDS plot helps visualize how drain current changes with drain-to-source voltage under different gate-bias conditions.

### 9.2 Key Observations

**1. Linear Region**

At low drain-to-source voltage, drain current increases approximately linearly with \(V_{DS}\).

**2. Saturation Region**

As \(V_{DS}\) approaches and exceeds the overdrive voltage, the transistor enters saturation.

**3. Effect of Gate Voltage**

Increasing \(V_{GS}\) increases the drain current because a stronger inversion channel is formed.

**4. Channel-Length Modulation**

Practical saturation characteristics can show a slight positive slope due to channel-length modulation.

*The observations describe the expected NMOS behavior. The actual plotted waveforms should be checked against the simulation output.*

### 9.3 Simulation Screenshots

Add the actual screenshots generated from your Ngspice session in this section.

Suggested screenshot organization:

```text
Day-01/
│
├── README.md
├── CMOS_NOTES_DAY1.pdf
│
└── Screenshots/
    ├── sky130_model_files.png
    ├── id_vs_vds.png
    └── id_vs_vds_zoomed.png
```

After uploading the screenshots, embed them here:

```markdown
![SKY130 Model Files](Screenshots/sky130_model_files.png)

![NMOS ID-VDS Characteristics](Screenshots/id_vs_vds.png)

![Zoomed NMOS ID-VDS Characteristics](Screenshots/id_vs_vds_zoomed.png)
```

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
- SPICE netlist structure and transistor instantiation.
- DC voltage sweeps using Ngspice.
- Generation and interpretation of NMOS ID–VDS characteristics.
- The importance of transistor-level simulation in CMOS circuit design.

---

## 11. Important Equations – Quick Reference

### 1. Overdrive Voltage

\[
\boxed{
V_{OV}=V_{GS}-V_T
}
\]

### 2. Body Effect

\[
\boxed{
V_T=V_{T0}+\gamma
\left[
\sqrt{2\phi_F+V_{SB}}
-
\sqrt{2\phi_F}
\right]
}
\]

### 3. Transconductance Parameter

\[
\boxed{
k_n=\mu_n C_{ox}\frac{W}{L}
}
\]

### 4. Linear-Region Drain Current

\[
\boxed{
I_D=k_n
\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^{2}}{2}
\right]
}
\]

### 5. Saturation Boundary

\[
\boxed{
V_{DS}=V_{GS}-V_T
}
\]

### 6. Ideal Saturation Current

\[
\boxed{
I_{D,sat}=\frac{k_n}{2}(V_{GS}-V_T)^2
}
\]

### 7. Saturation Current with Channel-Length Modulation

\[
\boxed{
I_D=\frac{k_n}{2}(V_{GS}-V_T)^2
(1+\lambda V_{DS})
}
\]

---

## 12. Conclusion

Day 01 established the fundamental understanding of NMOS transistor operation and transistor-level circuit simulation.

The theoretical study of threshold voltage, body effect, drain-current equations, linear operation, saturation, and channel-length modulation was connected to a practical DC simulation using the SKY130 PDK and Ngspice.

The ID–VDS characteristics provide an understanding of how gate voltage and drain voltage influence NMOS drain current.

This experiment forms the foundation for further study of CMOS inverter characteristics, transistor-level circuit behavior, and standard-cell characterization.

---

### Tools and Technologies

`SKY130 PDK` · `Ngspice` · `SPICE` · `Linux` · `CMOS Circuit Design`

**Learning Track:** CMOS Circuit Design and SPICE Simulations using SKY130 – VSDIAT
