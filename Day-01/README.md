
# CMOS and SPICE — Day 01

## Introduction

This repository documents my learning of **CMOS fundamentals, NMOS transistor operation, MOSFET characteristics, and SPICE simulation** using the SKY130 process design kit (PDK).

The objective of Day 01 is to understand how an NMOS transistor operates in different regions and how its electrical behaviour can be studied using circuit simulation.

## Topics Covered

- Introduction to CMOS technology
- NMOS transistor structure and operation
- Threshold voltage
- Body effect
- NMOS operating regions
- Drain current equations
- Channel length modulation
- Introduction to SPICE simulation
- SKY130 PDK and NMOS device models
- DC operating point and DC sweep analysis

---

## 1. NMOS Transistor Fundamentals

An NMOS (N-channel Metal-Oxide-Semiconductor) transistor is a voltage-controlled semiconductor device.

It consists of four terminals:

| Terminal | Symbol | Function |
|---|---|---|
| Gate | G | Controls the channel formation |
| Drain | D | Current enters or leaves the drain terminal, depending on operating conditions |
| Source | S | Provides the source terminal for channel carriers |
| Body | B | Semiconductor substrate terminal |

The gate voltage controls the formation of a conductive channel between the drain and source.

When the gate-to-source voltage exceeds the threshold voltage, an inversion channel forms and the transistor can conduct current.

### Important voltages

Gate-to-source voltage:

$$
V_{GS}=V_G-V_S
$$

Drain-to-source voltage:

$$
V_{DS}=V_D-V_S
$$

Source-to-body voltage:

$$
V_{SB}=V_S-V_B
$$

---

## 2. Threshold Voltage

The **threshold voltage** (\(V_T\)) is the minimum gate-to-source voltage required to form a strong inversion channel in an NMOS transistor.

The transistor begins conducting significantly when:

$$
V_{GS}>V_T
$$

Threshold voltage depends on several factors, including:

- Semiconductor substrate doping
- Oxide thickness
- Gate material and work-function difference
- Source-to-body voltage
- Manufacturing process variations
- Temperature

### Body Effect

The body effect describes the change in threshold voltage caused by a difference in voltage between the source and body terminals.

The threshold voltage with body bias is:

$$
V_T=V_{T0}+\gamma
\left[
\sqrt{2\phi_F+V_{SB}}-\sqrt{2\phi_F}
\right]
$$

Where:

- \(V_T\) = Threshold voltage with body bias
- \(V_{T0}\) = Threshold voltage when \(V_{SB}=0\)
- \(\gamma\) = Body-effect coefficient
- \(\phi_F\) = Fermi potential
- \(V_{SB}\) = Source-to-body voltage

For a typical NMOS transistor, increasing positive \(V_{SB}\) increases the threshold voltage.

### Overdrive Voltage

The overdrive voltage is the gate-to-source voltage above the threshold voltage.

$$
V_{OV}=V_{GS}-V_T
$$

It determines how strongly the transistor is turned on.

---

## 3. NMOS Operating Regions

An NMOS transistor operates in three main regions:

1. Cutoff region
2. Linear (Triode) region
3. Saturation region

### 3.1 Cutoff Region

The transistor is in cutoff when the gate-to-source voltage is below the threshold voltage.

Condition:

$$
V_{GS}<V_T
$$

Ideally, the drain current is zero:

$$
I_D\approx 0
$$

In practical devices, a small subthreshold leakage current may still flow.

### 3.2 Linear (Triode) Region

The transistor operates in the linear region when:

$$
V_{GS}>V_T
$$

and

$$
0\leq V_{DS}<V_{GS}-V_T
$$

A conductive channel exists between the source and drain.

The ideal long-channel drain current equation is:

$$
I_D=k_n
\left[
(V_{GS}-V_T)V_{DS}
-\frac{V_{DS}^{2}}{2}
\right]
$$

Where:

$$
k_n=\mu_n C_{ox}\frac{W}{L}
$$

Here:

- \(\mu_n\) = Electron mobility
- \(C_{ox}\) = Gate oxide capacitance per unit area
- \(W\) = Channel width
- \(L\) = Channel length

For small \(V_{DS}\), the drain current can be approximated as:

$$
I_D\approx k_n(V_{GS}-V_T)V_{DS}
$$

The transistor behaves approximately like a voltage-controlled resistor.

Approximate ON resistance:

$$
R_{ON}\approx
\frac{1}{k_n(V_{GS}-V_T)}
$$

### 3.3 Saturation Region

The transistor operates in saturation when:

$$
V_{GS}>V_T
$$

and

$$
V_{DS}\geq V_{GS}-V_T
$$

The channel is pinched off near the drain end.

The boundary between the linear and saturation regions is:

$$
V_{DS(sat)}=V_{GS}-V_T
$$

The ideal long-channel saturation drain current is:

$$
I_{D(sat)}=
\frac{1}{2}k_n(V_{GS}-V_T)^2
$$

The saturation current is approximately independent of \(V_{DS}\) in the ideal long-channel model.

### Channel Length Modulation

In practical MOSFETs, the effective channel length decreases as the drain-to-source voltage increases in saturation.

The effective channel length is:

$$
L_{eff}=L-\Delta L
$$

The drain current can be approximated by including channel length modulation:

$$
I_D=
\frac{1}{2}k_n(V_{GS}-V_T)^2
(1+\lambda V_{DS})
$$

Where:

- \(\lambda\) = Channel length modulation coefficient
- \(V_{DS}\) = Drain-to-source voltage

This effect causes the saturation drain current to increase slightly with increasing \(V_{DS}\).

---

## 4. Introduction to SPICE Simulation

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is used to simulate and analyse electronic circuits using mathematical models of circuit components.

SPICE helps engineers understand circuit behaviour before physical fabrication.

### Common SPICE Analyses

| Analysis | Description |
|---|---|
| `.op` | Calculates the DC operating point |
| `.dc` | Performs a DC voltage or current sweep |
| `.tran` | Performs transient time-domain analysis |
| `.ac` | Performs small-signal AC frequency analysis |

For this experiment, `.op` and `.dc` analyses are used to study NMOS behaviour.

---

## 5. SKY130 PDK

The SKY130 PDK provides semiconductor process information and device models for circuit design and simulation.

It includes transistor models, technology files, and other information required for semiconductor design workflows.

### NMOS Device Used

| Parameter | Value |
|---|---|
| PDK | SKY130 |
| Device | `sky130_fd_pr__nfet_01v8` |
| Transistor type | NMOS |
| Model corner | `tt` |
| Supply voltage used | 1.8 V |
| Channel width parameter | 5 |
| Channel length parameter | 2 |

The model corner `tt` represents the Typical-Typical process corner.

The width and length values are the geometry parameters specified in the netlist. Their physical interpretation depends on the model's geometry scaling conventions.

---

## 6. NMOS SPICE Netlist

The following netlist is used for the NMOS DC simulation.

**File:** `day1_nmos.spice`

```spice
* Day 01 - NMOS DC Simulation using SKY130

.param temp=27

.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* NMOS transistor
* Terminal order: Drain Gate Source Body
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2

* Gate input resistor
R1 n1 in 55

* Voltage sources
Vdd vdd 0 1.8V
Vin in 0 1.8V

* DC operating point analysis
.op

* DC sweep analysis
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

### Netlist Explanation

| Statement | Purpose |
|---|---|
| `.param temp=27` | Defines a temperature parameter |
| `.lib ... tt` | Loads the SKY130 Typical-Typical model corner |
| `XM1` | Instantiates the SKY130 NMOS device |
| `R1 n1 in 55` | Connects a 55-ohm resistor between input and gate node |
| `Vdd` | Defines the drain supply voltage |
| `Vin` | Defines the gate input voltage |
| `.op` | Performs DC operating point analysis |
| `.dc` | Performs DC voltage sweeps |
| `.control` | Starts the SPICE control block |
| `run` | Executes the simulation |
| `display` | Displays available simulation vectors |
| `setplot dc1` | Selects the DC analysis plot |
| `.end` | Ends the netlist |

### NMOS Terminal Connection

The MOSFET instance follows this terminal order:

$$
D\quad G\quad S\quad B
$$

For this experiment:

| Terminal | Connection |
|---|---|
| Drain | Vdd |
| Gate | n1 |
| Source | Ground |
| Body | Ground |

The input voltage `Vin` is connected to the gate node through the 55-ohm resistor.

---

## 7. DC Sweep Analysis

The DC sweep command used in this experiment is:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

This command performs a nested DC sweep.

### Drain Supply Sweep

The drain supply voltage is swept from 0 V to 1.8 V in steps of 0.1 V.

$$
N_{Vdd}=\frac{1.8-0}{0.1}+1
$$

$$
N_{Vdd}=19
$$

### Gate Input Sweep

The gate input voltage is swept from 0 V to 1.8 V in steps of 0.2 V.

$$
N_{Vin}=\frac{1.8-0}{0.2}+1
$$

$$
N_{Vin}=10
$$

### Total Sweep Combinations

$$
N_{total}=19\times10
$$

$$
N_{total}=190
$$

Therefore, the simulation evaluates 190 combinations of the two swept voltage sources.

---

## 8. Running the Simulation

Open the terminal in the directory containing the netlist and run:

```bash
ngspice day1_nmos.spice
```

Alternatively, open the Ngspice interactive terminal:

```bash
ngspice
```

Then load the netlist:

```spice
source day1_nmos.spice
```

The simulation executes the DC analysis and makes the resulting vectors available for inspection.

### Plotting Drain Current

The drain current can be plotted using:

```spice
plot -vdd#branch
```

The negative sign accounts for the current reference direction of the voltage source.

---

## 9. Simulation Observations

The DC sweep helps examine the relationship between the drain supply voltage, gate input voltage, and NMOS drain current.

Expected qualitative behaviour:

- When the gate voltage is below the threshold voltage, the transistor is in cutoff, apart from leakage current.
- When the transistor is turned on and the drain voltage is relatively small, it operates in the linear region.
- As the drain-to-source voltage increases, the transistor approaches saturation.
- In saturation, the drain current is approximately constant in the ideal long-channel model.
- Practical device models may show a gradual increase in drain current due to channel length modulation and other non-ideal effects.

**Note:** Actual current values and plots should be taken directly from the simulation output. No numerical simulation results are assumed in this README.

---

## 10. Simulation Screenshots

Add your actual Ngspice screenshots to the `Screenshots` folder.

Suggested folder structure:

```text
CMOS_and_SPICE/
│
└── Day-01/
    ├── README.md
    ├── day1_nmos.spice
    │
    └── Screenshots/
        ├── nmos_netlist.png
        ├── ngspice_terminal.png
        └── nmos_dc_plot.png
```

Once the screenshots are uploaded, add them to this README using:

```markdown
![NMOS SPICE Netlist](Screenshots/nmos_netlist.png)

![Ngspice Terminal](Screenshots/ngspice_terminal.png)

![NMOS DC Simulation Plot](Screenshots/nmos_dc_plot.png)
```

Replace the example filenames with the exact filenames in your repository.

---

## 11. Key Learnings

Through this experiment, I learned:

- The basic structure and operation of an NMOS transistor.
- The significance of threshold voltage in MOSFET operation.
- How body bias affects threshold voltage.
- The differences between cutoff, linear, and saturation regions.
- The mathematical relationship between drain current and terminal voltages.
- The purpose of SPICE simulation in circuit analysis.
- How to use a SKY130 NMOS device model in an Ngspice netlist.
- How to perform DC operating point and DC sweep analyses.
- How to inspect and plot simulation results.

---

## Conclusion

Day 01 established the fundamentals of NMOS transistor operation and SPICE-based circuit simulation.

The experiment connected MOSFET operating-region theory with a practical DC simulation using the SKY130 PDK and Ngspice.

Understanding these fundamentals provides a foundation for further study of CMOS circuits, transistor-level design, and VLSI design methodologies.

---

**Tools Used:** Ngspice | SKY130 PDK | Ubuntu (WSL)

**Repository:** CMOS_and_SPICE

**Learning Track:** CMOS Fundamentals and SPICE Simulation
