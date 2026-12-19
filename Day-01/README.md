
# Day 01 – CMOS Fundamentals and NMOS Transistor Characteristics Using SKY130

## 1. Introduction

Day 01 focuses on understanding CMOS fundamentals, NMOS transistor operation, MOSFET characteristics, and SPICE-based circuit simulation using the SKY130 Process Design Kit (PDK).

The objective is to understand how an NMOS transistor behaves under different biasing conditions and analyse its electrical characteristics through simulation.

### Topics Covered

- Introduction to CMOS technology.
- NMOS transistor structure and operation.
- Threshold voltage and channel formation.
- Body effect.
- NMOS drain current characteristics.
- Cutoff, linear, and saturation regions.
- Channel-length modulation.
- Introduction to SPICE simulation.
- SKY130 PDK and transistor model exploration.
- DC operating-point and DC sweep analysis using Ngspice.

---

## 2. NMOS Transistor Structure

A Metal-Oxide-Semiconductor Field-Effect Transistor (MOSFET) is a voltage-controlled semiconductor device widely used in digital and analog integrated circuits.

An NMOS transistor consists of four terminals:

1. **Gate (G):** Controls the formation of the conducting channel.
2. **Drain (D):** Terminal through which conventional drain current enters the NMOS.
3. **Source (S):** Terminal from which electrons enter the channel.
4. **Body (B):** Semiconductor substrate in which the transistor is fabricated.

The gate is insulated from the semiconductor by a thin oxide layer.

### Working Principle

- When the gate-to-source voltage is below the threshold voltage, the transistor is in the cutoff region.
- When the gate-to-source voltage exceeds the threshold voltage, an inversion channel forms beneath the gate.
- Applying a drain-to-source voltage causes electrons to move through the channel.
- The gate voltage controls the channel conductivity and drain current.

---

## 3. Threshold Voltage and Channel Formation

Threshold voltage is the minimum gate-to-source voltage required to form a strong inversion channel in an NMOS transistor.

It is represented by:

$$
\boxed{V_T}
$$

When the applied gate-to-source voltage is below the threshold voltage, the transistor operates in the cutoff region.

### 3.1 Body Effect

The threshold voltage of a MOSFET changes when the source-to-body voltage changes. This phenomenon is called the **Body Effect**.

The threshold voltage considering body effect is:

$$
\boxed{
V_T = V_{T0} + \gamma
\left[
\sqrt{2\phi_F + V_{SB}}
-
\sqrt{2\phi_F}
\right]
}
$$

Where:

- $V_T$ = Threshold voltage with body effect.
- $V_{T0}$ = Threshold voltage at zero source-to-body bias.
- $\gamma$ = Body-effect coefficient.
- $\phi_F$ = Fermi potential magnitude.
- $V_{SB}$ = Source-to-body voltage.

**Observation:** Increasing the reverse bias between the source and body increases the NMOS threshold voltage.

### 3.2 Overdrive Voltage

Overdrive voltage is the amount by which the gate-to-source voltage exceeds the threshold voltage.

$$
\boxed{
V_{OV} = V_{GS} - V_T
}
$$

Where:

- $V_{OV}$ = Overdrive voltage.
- $V_{GS}$ = Gate-to-source voltage.
- $V_T$ = Threshold voltage.

---

## 4. NMOS Operating Regions

An NMOS transistor operates in three major regions:

1. Cutoff region.
2. Linear or Triode region.
3. Saturation region.

### 4.1 Cutoff Region

The cutoff condition is:

$$
\boxed{V_{GS} < V_T}
$$

In the ideal MOSFET model, the drain current is approximately zero.

$$
\boxed{I_D \approx 0}
$$

The transistor behaves like an open switch in the ideal cutoff model.

Practical transistor models also account for subthreshold leakage current.

### 4.2 Linear or Triode Region

The linear region occurs when the gate-to-source voltage exceeds the threshold voltage and the drain-to-source voltage is smaller than the overdrive voltage.

The conditions are:

$$
\boxed{V_{GS} > V_T}
$$

$$
\boxed{
0 \leq V_{DS} < V_{GS} - V_T
}
$$

In this region, a conducting channel exists between the source and drain.

The drain current is given by:

$$
\boxed{
I_D = k_n
\left[
(V_{GS}-V_T)V_{DS}
-
\frac{V_{DS}^{2}}{2}
\right]
}
$$

The transconductance parameter is:

$$
\boxed{
k_n = \mu_n C_{ox}\frac{W}{L}
}
$$

Where:

- $I_D$ = Drain current.
- $\mu_n$ = Electron mobility.
- $C_{ox}$ = Gate oxide capacitance per unit area.
- $W$ = Channel width.
- $L$ = Channel length.

For a small drain-to-source voltage, the quadratic term can be neglected.

The approximate drain current becomes:

$$
\boxed{
I_D \approx k_n(V_{GS}-V_T)V_{DS}
}
$$

The approximate ON resistance is:

$$
\boxed{
R_{ON} \approx
\frac{1}{k_n(V_{GS}-V_T)}
}
$$

**Observation:** In the linear region, the NMOS behaves approximately like a voltage-controlled resistor.

### 4.3 Saturation Region

As the drain-to-source voltage increases, the inversion channel becomes narrower near the drain.

The boundary between the linear and saturation regions occurs when:

$$
\boxed{
V_{DS(sat)} = V_{GS}-V_T
}
$$

The saturation condition is:

$$
\boxed{
V_{DS} \geq V_{GS}-V_T
}
$$

At the onset of saturation, the channel is pinched off near the drain.

The ideal saturation drain current is:

$$
\boxed{
I_{D(sat)} =
\frac{1}{2}k_n(V_{GS}-V_T)^2
}
$$

**Observation:** In the ideal long-channel model, the saturation drain current is independent of drain-to-source voltage.

### 4.4 Channel-Length Modulation

In a practical MOSFET, increasing the drain-to-source voltage beyond the saturation boundary slightly reduces the effective channel length.

This phenomenon is called **Channel-Length Modulation**.

The effective channel length is:

$$
\boxed{
L_{eff} = L-\Delta L
}
$$

The drain current considering channel-length modulation is:

$$
\boxed{
I_D =
\frac{1}{2}k_n(V_{GS}-V_T)^2
(1+\lambda V_{DS})
}
$$

Where:

- $\lambda$ = Channel-length modulation parameter.
- $V_{DS}$ = Drain-to-source voltage.
- $L_{eff}$ = Effective channel length.
- $\Delta L$ = Reduction in channel length.

**Observation:** Channel-length modulation causes the saturation-region drain current to increase slightly with drain-to-source voltage.

---

## 5. Introduction to SPICE

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is used to simulate and analyse the electrical behaviour of electronic circuits.

SPICE helps circuit designers evaluate circuit behaviour before physical fabrication.

### Common SPICE Analyses

| Analysis | Description |
|---|---|
| `.op` | Calculates the DC operating point. |
| `.dc` | Performs DC voltage or current sweeps. |
| `.tran` | Performs transient analysis. |
| `.ac` | Performs AC frequency analysis. |

### Tools Used

- **Ngspice:** Open-source circuit simulation tool.
- **SKY130 PDK:** Open-source 130 nm process design kit.
- **SkyWater Device Models:** Semiconductor device models used for circuit simulation.

---

## 6. SKY130 PDK – NMOS Device

The SKY130 PDK provides technology files, transistor models, and design information for the SkyWater 130 nm process.

The NMOS device used in this exercise is:

`sky130_fd_pr__nfet_01v8`

### Device Configuration

| Parameter | Value |
|---|---|
| Technology | SKY130 |
| Device Type | NMOS |
| Device Model | `sky130_fd_pr__nfet_01v8` |
| Channel Width (W) | 5 |
| Channel Length (L) | 2 |
| Supply Voltage | 1.8 V |
| Temperature Parameter | 27°C |
| Process Corner | TT |

The TT corner represents the Typical-Typical process condition.

*Note: The width and length values above are the values specified in the netlist. Their physical units depend on the model's geometry scaling configuration.*

---

## 7. NMOS SPICE Netlist

The following netlist is used to configure the NMOS transistor and perform DC analysis.

```spice
* Model Description
.param temp=27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2

R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

### 7.1 Netlist Explanation

| Netlist Element | Description |
|---|---|
| `.param temp=27` | Defines a temperature parameter. |
| `.lib ... tt` | Loads the SKY130 Typical-Typical model corner. |
| `XM1` | Instantiates the SKY130 NMOS device. |
| `w=5` | Specifies the transistor width parameter. |
| `l=2` | Specifies the transistor length parameter. |
| `R1` | Connects a 55 Ω series resistance to the gate input. |
| `Vdd` | Drain supply voltage source. |
| `Vin` | Gate input voltage source. |
| `.op` | Performs DC operating-point analysis. |
| `.dc` | Performs a double DC sweep. |
| `.control` | Starts the Ngspice control block. |
| `run` | Executes the simulation. |
| `display` | Displays available simulation vectors. |
| `setplot dc1` | Selects the DC analysis plot. |
| `.end` | Terminates the netlist. |

### 7.2 NMOS Terminal Connections

The NMOS subcircuit instance uses the terminal order:

$$
\boxed{
D \quad G \quad S \quad B
}
$$

For the instance:

```spice
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
```

The connections are:

| Terminal | Connection |
|---|---|
| Drain | `Vdd` |
| Gate | `n1` |
| Source | Ground |
| Body | Ground |

The gate input `Vin` is connected to `n1` through the 55 Ω resistor.

---

## 8. DC Sweep Analysis

The DC sweep command used in the netlist is:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

This command performs a nested DC sweep.

### 8.1 Drain Voltage Sweep

The drain supply voltage is varied from 0 V to 1.8 V in increments of 0.1 V.

$$
\boxed{
V_{DD}: 0 \rightarrow 1.8\text{ V}
}
$$

$$
\boxed{
\Delta V_{DD}=0.1\text{ V}
}
$$

Number of drain voltage points:

$$
N_{VDD} =
\frac{1.8-0}{0.1}+1
$$

$$
\boxed{
N_{VDD}=19
}
$$

### 8.2 Gate Input Voltage Sweep

The gate input voltage is varied from 0 V to 1.8 V in increments of 0.2 V.

$$
\boxed{
V_{in}: 0 \rightarrow 1.8\text{ V}
}
$$

$$
\boxed{
\Delta V_{in}=0.2\text{ V}
}
$$

Number of gate input voltage points:

$$
N_{Vin} =
\frac{1.8-0}{0.2}+1
$$

$$
\boxed{
N_{Vin}=10
}
$$

### 8.3 Total Sweep Combinations

The total number of voltage combinations is:

$$
N_{total}=N_{VDD}\times N_{Vin}
$$

$$
N_{total}=19\times10
$$

$$
\boxed{
N_{total}=190
}
$$

The sweep produces 190 voltage combinations.

---

## 9. Running the Simulation Using Ngspice

Ngspice is used to execute the SPICE netlist and inspect the simulation results.

### Run the Netlist

```bash
ngspice day1_nmos.spice
```

Alternatively, start Ngspice first:

```bash
ngspice
```

Then load the netlist:

```spice
source day1_nmos.spice
```

### Plot Drain Current

The drain current can be plotted using:

```spice
plot -vdd#branch
```

The negative sign accounts for the voltage-source current reference direction in Ngspice.

### Simulation Workflow

1. Load the SKY130 device model.
2. Configure the NMOS transistor.
3. Define the drain and gate input voltage sources.
4. Execute the DC operating-point analysis.
5. Perform the nested DC sweep.
6. Inspect the generated simulation vectors.
7. Plot the drain current characteristics.

---

## 10. Simulation Results and Observations

The DC sweep is used to study how the NMOS drain current changes with drain voltage for different gate input voltage values.

### Expected NMOS Characteristics

**Cutoff Region**

- Gate-to-source voltage is below threshold voltage.
- The transistor is ideally OFF.
- Drain current is approximately zero in the ideal model.

**Linear Region**

- Gate-to-source voltage exceeds threshold voltage.
- A conducting channel exists.
- Drain current increases with drain-to-source voltage.

**Saturation Region**

- Drain-to-source voltage reaches or exceeds the saturation boundary.
- The channel is pinched off near the drain.
- Drain current becomes relatively constant in the ideal model.

**Channel-Length Modulation**

- Practical transistor models show a slight increase in drain current with increasing drain-to-source voltage in saturation.

### Simulation Screenshots

Upload the actual simulation screenshots into a `Screenshots` folder and embed them here.

Example:

```markdown
![NMOS DC Sweep](Screenshots/nmos_dc_sweep.png)

![NMOS Drain Current Characteristics](Screenshots/nmos_characteristics.png)
```

*The image filenames above are examples. Replace them with the actual filenames uploaded to the repository.*

---

## 11. Important NMOS Equations – Quick Reference

### Threshold Voltage with Body Effect

$$
\boxed{
V_T = V_{T0} + \gamma
\left[
\sqrt{2\phi_F+V_{SB}}
-
\sqrt{2\phi_F}
\right]
}
$$

### Overdrive Voltage

$$
\boxed{
V_{OV}=V_{GS}-V_T
}
$$

### Transconductance Parameter

$$
\boxed{
k_n=\mu_n C_{ox}\frac{W}{L}
}
$$

### Cutoff Region

$$
\boxed{V_{GS}<V_T}
$$

$$
\boxed{I_D\approx0}
$$

### Linear Region

$$
\boxed{
0\leq V_{DS}<V_{GS}-V_T
}
$$

### Linear Region Drain Current

$$
\boxed{
I_D=k_n
\left[
(V_{GS}-V_T)V_{DS}
-
\frac{V_{DS}^{2}}{2}
\right]
}
$$

### Small Drain Voltage Approximation

$$
\boxed{
I_D\approx k_n(V_{GS}-V_T)V_{DS}
}
$$

### ON Resistance

$$
\boxed{
R_{ON}\approx
\frac{1}{k_n(V_{GS}-V_T)}
}
$$

### Saturation Boundary

$$
\boxed{
V_{DS(sat)}=V_{GS}-V_T
}
$$

### Saturation Region

$$
\boxed{
V_{DS}\geq V_{GS}-V_T
}
$$

### Saturation Drain Current

$$
\boxed{
I_{D(sat)}
=
\frac{1}{2}k_n(V_{GS}-V_T)^2
}
$$

### Channel-Length Modulation

$$
\boxed{
I_D=
\frac{1}{2}k_n(V_{GS}-V_T)^2
(1+\lambda V_{DS})
}
$$

---

## 12. Key Learnings

Through this exercise, the following concepts were studied:

- Understanding the structure and working principle of an NMOS transistor.
- Understanding threshold voltage and inversion channel formation.
- Studying the effect of body bias on threshold voltage.
- Understanding cutoff, linear, and saturation operating regions.
- Learning the mathematical equations governing NMOS drain current.
- Understanding channel-length modulation.
- Exploring the SKY130 PDK and its NMOS device model.
- Writing and understanding a SPICE netlist.
- Performing DC operating-point and nested DC sweep analysis.
- Using Ngspice to inspect and plot transistor characteristics.

---

## 13. Conclusion

Day 01 introduced CMOS fundamentals and NMOS transistor characteristics using the SKY130 Process Design Kit.

The exercise covered NMOS transistor structure, threshold voltage, body effect, operating regions, and drain current equations.

A SKY130 NMOS device was configured using a SPICE netlist, and a nested DC sweep was defined using Ngspice to study its electrical behaviour.

This exercise establishes the foundation for further learning in CMOS circuit design, transistor-level simulation, and standard-cell characterization.

---

**Technology:** SKY130  
**Device:** `sky130_fd_pr__nfet_01v8`  
**Simulation Tool:** Ngspice  
**Analysis:** DC Operating Point and DC Sweep  
**Repository:** CMOS_and_SPICE  
**Directory:** Day-01
