# Day 01 – CMOS Circuit Design and SPICE Simulation

**Module:** CMOS Circuit Design and Simulation  
**Day:** 01  
**Focus:** NMOS transistor fundamentals, threshold voltage, body effect, drain current characteristics, operating regions, SPICE fundamentals and SKY130 PDK simulation.

## 1. Introduction

The first day focused on understanding the fundamentals of CMOS circuit design and transistor-level simulation using SPICE.

CMOS logic gates are constructed using NMOS and PMOS transistors. Understanding their electrical characteristics is essential for designing, analyzing and characterizing standard cells.

### Objectives

- Understand the physical structure of an NMOS transistor.
- Study threshold voltage and channel formation.
- Understand the body effect.
- Derive NMOS drain current equations.
- Analyze linear and saturation operating regions.
- Understand SPICE models and netlist structure.
- Perform NMOS DC simulation using the SKY130 PDK and ngspice.

## 2. NMOS Transistor Structure

An NMOS transistor is a four-terminal semiconductor device.

Its four terminals are:

- Gate (G)
- Drain (D)
- Source (S)
- Body/Bulk (B)

The basic NMOS structure consists of a p-type substrate, two heavily doped n+ regions forming the source and drain, a thin gate oxide and a gate electrode.

The gate voltage controls the formation of a conducting channel between the source and drain.

## 3. Threshold Voltage and Channel Formation

Threshold voltage (VT) is the gate-to-source voltage at which a strong inversion channel forms beneath the gate.

When VGS is increased:

1. Holes are repelled from the semiconductor surface.
2. A depletion region develops.
3. Electrons accumulate near the surface.
4. Strong inversion occurs, forming an n-type conducting channel.

Operating condition:

- VGS < VT: Cutoff region.
- VGS > VT: Channel formation is possible.

### 3.1 Body Effect

The body effect occurs when the source-to-body voltage changes the threshold voltage.

For an NMOS transistor, increasing VSB increases the threshold voltage.

The body-effect equation is:

VT = VT0 + γ [√(2φF + VSB) − √(2φF)]

Where:

- VT0 – Threshold voltage at zero body bias.
- γ – Body-effect coefficient.
- φF – Fermi potential.
- VSB – Source-to-body voltage.

**Observation:** A higher source-to-body reverse bias requires a higher gate voltage to establish strong inversion.

## 4. NMOS Drain Current Characteristics

The drain current depends on the gate-to-source voltage, drain-to-source voltage and transistor dimensions.

### 4.1 Linear (Resistive) Region

When:

VGS > VT

and

VDS ≤ VGS − VT

The drain current is:

ID = μn Cox (W/L) [(VGS − VT)VDS − VDS²/2]

Define:

kn = μn Cox (W/L)

Therefore:

ID = kn [(VGS − VT)VDS − VDS²/2]

For small VDS:

ID ≈ kn (VGS − VT)VDS

In this region, the NMOS behaves approximately like a voltage-controlled resistor.

### 4.2 Saturation Region

Pinch-off occurs when:

VDS = VGS − VT

For saturation:

VDS ≥ VGS − VT

The ideal saturation drain current is:

ID,sat = (kn/2)(VGS − VT)²

### 4.3 Channel-Length Modulation

In practical transistors, the saturation current increases slightly with VDS because the effective channel length decreases.

The modified equation is:

ID = (kn/2)(VGS − VT)²(1 + λVDS)

Where λ is the channel-length modulation parameter.

## 5. Introduction to SPICE

SPICE (Simulation Program with Integrated Circuit Emphasis) is used to simulate electrical circuits at the transistor level.

It helps analyze:

- Voltage and current characteristics.
- Transistor operating regions.
- Switching behavior.
- Propagation delay.
- Rise and fall transition times.

SPICE requires three important elements:

1. Technology model files.
2. Circuit netlist.
3. Simulation commands.

SPICE simulation results are also used in standard-cell characterization, which generates timing information for Static Timing Analysis (STA).

## 6. SKY130 PDK – NMOS Simulation

For the practical experiment, the SKY130 open-source process design kit was used with ngspice.

### 6.1 Model Files

The following SKY130 model files were explored:

- `sky130_fd_pr__nfet_01v8__tt.pm3.spice`
- `sky130_fd_pr__nfet_01v8__tt.corner.spice`
- `sky130_fd_pr/models/sky130.lib.spice`

The `tt` designation represents the typical-typical process corner.

### 6.2 Simulation Netlist

**File:** `day1_nfet_idvds_L2_W5.spice`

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

### 6.3 Netlist Explanation

| Component | Purpose |
|---|---|
| `.param temp=27` | Defines the temperature parameter. |
| `.lib` | Includes the SKY130 model library at the TT corner. |
| `XM1` | Instantiates the SKY130 NMOS subcircuit. |
| `R1` | Connects the input source to the gate. |
| `Vdd` | Drain supply voltage. |
| `Vin` | Gate input voltage. |
| `.op` | Calculates the DC operating point. |
| `.dc` | Performs nested DC voltage sweeps. |
| `.control` | Starts the ngspice control section. |
| `run` | Executes the simulation. |
| `.end` | Terminates the netlist. |

The MOSFET subcircuit terminal order is:

**Drain – Gate – Source – Bulk**

The DC sweep varies:

- VDS from 0 V to 1.8 V in 0.1 V steps.
- VGS from 0 V to 1.8 V in 0.2 V steps.

### 6.4 Running the Simulation

Command:

```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

To plot the drain current against drain voltage:

```spice
plot -vdd#branch
```
The negative sign is used because ngspice reports current entering the positive terminal of the voltage source using its sign convention.
<img width="1447" height="707" alt="Screenshot 2026-12-17 193123" src="https://github.com/user-attachments/assets/6071cd79-3200-465a-8eef-fcca165e917a" />

## 7. Simulation Results

### NMOS ID–VDS Characteristics

The DC sweep produces a family of drain-current curves for different gate-to-source voltages.

**Simulation waveform:**
<img width="1917" height="1117" alt="Screenshot 2026-12-17 193537" src="https://github.com/user-attachments/assets/913d137b-119a-4892-a93f-e7b64a2c2903" />

### Observations

1. Drain current increases with increasing VDS in the linear region.
2. At higher VDS, the transistor approaches saturation.
3. Increasing VGS increases the drain current.
4. The saturation current shows a slight increase with VDS due to channel-length modulation.

*Note: The observations describe the expected behavior. The actual plotted waveform should be checked against the simulation output.*

## 8. Key Learnings

Through Day 1, I learned:

- The four-terminal structure of an NMOS transistor.
- How threshold voltage controls channel formation.
- How body bias affects threshold voltage.
- The derivation of NMOS drain current equations.
- The difference between linear and saturation regions.
- The significance of pinch-off and channel-length modulation.
- The role of SPICE models in transistor-level circuit simulation.
- How to use SKY130 PDK model files with ngspice.
- How DC sweeps generate NMOS ID–VDS characteristics.

## 9. Important Equations – Quick Reference

| Parameter | Equation |
|---|---|
| Overdrive voltage | VOV = VGS − VT |
| Body effect | VT = VT0 + γ(√(2φF + VSB) − √(2φF)) |
| Linear-region current | ID = kn[(VGS − VT)VDS − VDS²/2] |
| Saturation boundary | VDS = VGS − VT |
| Ideal saturation current | ID = (kn/2)(VGS − VT)² |
| Channel-length modulation | ID = (kn/2)(VGS − VT)²(1 + λVDS) |

## 10. Conclusion

Day 1 established the fundamental understanding of NMOS transistor operation and transistor-level circuit simulation.

The theoretical study of threshold voltage, body effect, linear operation and saturation was complemented by a practical DC simulation using the SKY130 PDK and ngspice.

This experiment provides the foundation for understanding CMOS inverter characteristics, transistor behavior and subsequent circuit characterization.

---

**Tools & Technologies:** SKY130 PDK | ngspice | SPICE | Linux | CMOS Circuit Design

**Learning Track:** CMOS Circuit Design and SPICE Simulations using SKY130 – VSDIAT
