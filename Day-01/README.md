
# Day 01 – CMOS Fundamentals and NMOS Transistor Characteristics Using SKY130

## 1. Introduction

Day 01 focuses on understanding the fundamentals of CMOS technology, NMOS transistor operation, MOSFET characteristics, and SPICE-based circuit simulation using the SKY130 Process Design Kit (PDK).

The objective is to understand how an NMOS transistor operates under different biasing conditions and how its electrical characteristics can be analysed through circuit simulation.

### Topics Covered

- Introduction to CMOS technology.
- NMOS transistor structure and operation.
- Threshold voltage and channel formation.
- Body effect.
- NMOS drain current characteristics.
- Linear and saturation operating regions.
- Introduction to SPICE simulation.
- SKY130 PDK and NMOS device simulation.
- DC operating point and DC sweep analysis.

---

## 2. NMOS Transistor Structure

A Metal-Oxide-Semiconductor Field-Effect Transistor (MOSFET) is a voltage-controlled semiconductor device used for switching and amplification.

An NMOS transistor consists of:

- **Gate:** Controls the formation of the conducting channel.
- **Drain:** Collects electrons flowing through the channel.
- **Source:** Supplies electrons to the channel.
- **Body (Substrate):** Semiconductor region in which the transistor is fabricated.

The gate is electrically insulated from the semiconductor channel by a thin oxide layer.

### NMOS Transistor Structure

![NMOS Transistor Structure](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/MOSFET_cross_section.svg/640px-MOSFET_cross_section.svg.png)

### Working Principle

1. When the gate-to-source voltage is below the threshold voltage, the transistor remains in the cutoff region.
2. When the gate-to-source voltage exceeds the threshold voltage, an inversion channel forms beneath the gate.
3. Applying a drain-to-source voltage causes electrons to move from source to drain.
4. The drain current is controlled by the gate voltage.

---

## 3. Threshold Voltage and Channel Formation

The threshold voltage is the minimum gate-to-source voltage required to form a conducting inversion channel in an NMOS transistor.

The threshold voltage is represented by:

$$
\boxed{V_T}
$$

When:

$$
V_{GS}<V_T
$$

The transistor operates in the cutoff region.

When:

$$
V_{GS}>V_T
$$

An inversion channel forms, allowing drain current to flow.

### 3.1 Body Effect

The threshold voltage of a MOSFET changes with the source-to-body voltage.

This phenomenon is known as the **Body Effect**.

The threshold voltage considering body effect is:

$$
\boxed{
V_T=V_{T0}+\gamma
\left(
\sqrt{2\phi_F+V_{SB}}
-
\sqrt{2\phi_F}
\right)
}
$$

Where:

- $V_T$ = Threshold voltage with body effect.
- $V_{T0}$ = Threshold voltage when source and body are at the same potential.
- $\gamma$ = Body-effect coefficient.
- $\phi_F$ = Fermi potential magnitude.
- $V_{SB}$ = Source-to-body voltage.

**Observation:** Increasing the reverse bias between source and body increases the threshold voltage of an NMOS transistor.

### 3.2 Overdrive Voltage

The overdrive voltage is the voltage available beyond the threshold voltage to form and control the inversion channel.

$$
\boxed{
V_{OV}=V_{GS}-V_T
}
$$

Where:

- $V_{OV}$ = Overdrive voltage.
- $V_{GS}$ = Gate-to-source voltage.
- $V_T$ = Threshold voltage.

---

## 4. NMOS Drain Current Characteristics

The drain current of an NMOS transistor depends on the gate-to-source voltage and drain-to-source voltage.

The transistor operates in three major regions:

### 4.1 Cutoff Region

Condition:

$$
\boxed{V_{GS}<V_T}
$$

Drain current:

$$
\boxed{I_D\approx 0}
$$

In the ideal MOSFET model, the drain current is zero. Practical MOSFET models include subthreshold leakage current.

### 4.2 Linear or Triode Region

Conditions:

$$
V_{GS}>V_T
$$

$$
0\leq V_{DS}<V_{GS}-V_T
$$

In this region, a conducting channel exists between drain and source.

The drain current is given by:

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

Where the transconductance parameter is:

$$
\boxed{
k_n=\mu_n C_{ox}\frac{W}{L}
}
$$

Where:

- $\mu_n$ = Electron mobility.
- $C_{ox}$ = Gate oxide capacitance per unit area.
- $W$ = Channel width.
- $L$ = Channel length.

For small drain-to-source voltage:

$$
\boxed{
I_D\approx k_n(V_{GS}-V_T)V_{DS}
}
$$

The approximate ON resistance is:

$$
\boxed{
R_{ON}\approx
\frac{1}{k_n(V_{GS}-V_T)}
}
$$

### 4.3 Saturation Region

As the drain-to-source voltage increases, the channel gradually narrows near the drain.

The saturation boundary occurs when:

$$
\boxed{
V_{DS(sat)}=V_{GS}-V_T
}
$$

Condition for saturation:

$$
\boxed{
V_{DS}\geq V_{GS}-V_T
}
$$

The ideal saturation drain current is:

$$
\boxed{
I_{D(sat)}
=
\frac{1}{2}k_n(V_{GS}-V_T)^2
}
$$

### 4.4 Channel-Length Modulation

In a practical MOSFET, the saturation current slightly increases with drain-to-source voltage due to channel-length modulation.

The drain current considering channel-length modulation is:

$$
\boxed{
I_D=
\frac{1}{2}k_n(V_{GS}-V_T)^2
(1+\lambda V_{DS})
}
$$

Where:

- $\lambda$ = Channel-length modulation parameter.
- $V_{DS}$ = Drain-to-source voltage.

---

## 5. Introduction to SPICE

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is used to simulate and analyse the electrical behaviour of electronic circuits.

SPICE allows designers to study circuit performance without physically fabricating the circuit.

### Common SPICE Analyses

| Analysis | Purpose |
|---|---|
| `.op` | Determines the DC operating point. |
| `.dc` | Performs DC voltage or current sweeps. |
| `.tran` | Performs transient analysis. |
| `.ac` | Performs frequency-domain analysis. |

### Tools Used

- **Ngspice:** Circuit simulation engine.
- **SKY130 PDK:** Open-source 130 nm process design kit.
- **SkyWater Device Models:** Models describing semiconductor device behaviour.

---

## 6. SKY130 PDK – NMOS Simulation

The SKY130 PDK provides transistor models and technology information for simulating circuits using the SkyWater 130 nm process.

The NMOS device used in this experiment is:

`sky130_fd_pr__nfet_01v8`

### Device Parameters

| Parameter | Value |
|---|---|
| Technology | SKY130 |
| Device | NMOS |
| Model | `sky130_fd_pr__nfet_01v8` |
| Channel Width (W) | 5 µm |
| Channel Length (L) | 2 µm |
| Supply Voltage | 1.8 V |
| Temperature | 27°C |
| Process Corner | TT |

The TT corner represents the Typical-Typical process condition.

---

## 7. SPICE Netlist

The following netlist is used to simulate the NMOS transistor.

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

| Component | Description |
|---|---|
| `.param temp=27` | Sets the simulation temperature parameter. |
| `.lib ... tt` | Loads the SKY130 typical process corner. |
| `XM1` | Instantiates the SKY130 NMOS subcircuit. |
| `w=5` | Sets the transistor width to 5 µm. |
| `l=2` | Sets the transistor length to 2 µm. |
| `R1` | Series gate resistance of 55 Ω. |
| `Vdd` | Drain supply voltage source. |
| `Vin` | Gate input voltage source. |
| `.op` | Performs DC operating-point analysis. |
| `.dc` | Performs a double DC sweep. |
| `.control` | Begins the simulation control block. |
| `run` | Executes the simulation. |
| `display` | Displays available simulation vectors. |
| `setplot dc1` | Selects the DC analysis plot. |
| `.end` | Terminates the SPICE netlist. |

### 7.2 NMOS Terminal Connections

The NMOS subcircuit instance follows the terminal order:

$$
\boxed{
D\quad G\quad S\quad B
}
$$

For the given instance:

```spice
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
```

The connections are:

- Drain → `Vdd`
- Gate → `n1`
- Source → Ground
- Body → Ground

---

## 8. Running the Simulation

The simulation is performed using Ngspice with the SKY130 device model.

### Simulation Commands

Start Ngspice:

```bash
ngspice
```

Load the netlist:

```bash
source day1_nmos.spice
```

Alternatively, run the netlist directly:

```bash
ngspice day1_nmos.spice
```

The DC sweep command is:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

### DC Sweep Configuration

| Parameter | Start | Stop | Step |
|---|---:|---:|---:|
| Drain voltage (`Vdd`) | 0 V | 1.8 V | 0.1 V |
| Gate voltage (`Vin`) | 0 V | 1.8 V | 0.2 V |

The first source, `Vdd`, is swept as the inner sweep, while `Vin` is swept as the outer sweep.

---

## 9. Simulation Results and Observations

The DC sweep analysis is used to study the relationship between drain current and drain-to-source voltage for different gate-to-source voltage values.

### 9.1 Expected Characteristics

1. When the gate voltage is below the threshold voltage, the NMOS operates in the cutoff region.
2. When the gate voltage exceeds the threshold voltage, a conducting channel forms.
3. In the linear region, drain current increases with drain-to-source voltage.
4. In the saturation region, the drain current becomes relatively constant.
5. Practical device models may show a slight increase in saturation current due to channel-length modulation.

### 9.2 Plotting Drain Current

In Ngspice, the drain current can be plotted using:

```spice
plot -vdd#branch
```

The negative sign is used because of the current reference direction convention of the voltage source.

**Note:** The observations above describe the expected NMOS behaviour. Actual simulation plots and numerical values should be verified from the generated waveform.

### 9.3 Simulation Screenshots

Add your actual Ngspice screenshots here after uploading them into the repository.

Example repository structure:

```text
Day-01/
│
├── README.md
├── day1_nmos.spice
└── Screenshots/
    ├── nmos_dc_sweep.png
    └── nmos_characteristics.png
```

After uploading the screenshots, embed them using:

```markdown
![NMOS DC Sweep](Screenshots/nmos_dc_sweep.png)

![NMOS Characteristics](Screenshots/nmos_characteristics.png)
```

---

## 10. Important Equations – Quick Reference

### Threshold Voltage with Body Effect

$$
\boxed{
V_T=V_{T0}+\gamma
\left(
\sqrt{2\phi_F+V_{SB}}
-
\sqrt{2\phi_F}
\right)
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

## 11. Key Learnings

Through this Day 01 exercise, the following concepts were studied:

- Understanding the structure and operation of an NMOS transistor.
- Understanding threshold voltage and inversion channel formation.
- Studying the effect of body bias on threshold voltage.
- Understanding cutoff, linear, and saturation operating regions.
- Learning the mathematical expressions for NMOS drain current.
- Understanding the role of the SKY130 PDK in transistor-level simulation.
- Creating and analysing a SPICE netlist.
- Performing DC operating-point and DC sweep analysis using Ngspice.
- Understanding how transistor characteristics can be studied through simulation.

---

## 12. Conclusion

Day 01 provided an introduction to CMOS fundamentals and NMOS transistor characteristics using the SKY130 PDK.

The exercise covered transistor structure, threshold voltage, body effect, drain current equations, and the different operating regions of an NMOS transistor.

Using Ngspice, a SKY130 NMOS device was configured and a DC sweep analysis was set up to study its electrical behaviour.

This exercise establishes the foundation for further CMOS circuit design, transistor-level simulation, and standard-cell characterization.

---

**Repository:** CMOS_and_SPICE  
**Directory:** Day-01  
**Technology:** SKY130  
**Simulation Tool:** Ngspice
