
# CMOS and SPICE — Day 02
## Velocity Saturation and CMOS Voltage Transfer Characteristics (VTC)

## 1. Introduction

Day 02 focuses on understanding **velocity saturation in MOSFETs** and analyzing the **Voltage Transfer Characteristics (VTC) of a CMOS inverter** using SPICE simulations and the SKY130 PDK.

The objective is to understand how transistor dimensions and electric-field strength affect carrier velocity and drain current, and how complementary NMOS and PMOS transistors work together to perform logic inversion.

The practical study includes NMOS drain-current characteristics, threshold-voltage extraction, CMOS inverter operation, and load-line analysis.

## 2. Topics Covered

- Carrier velocity and electric field
- Velocity saturation effect
- Long-channel and short-channel MOSFETs
- Effect of transistor dimensions on drain current
- NMOS \(I_D\)-\(V_{DS}\) characteristics
- NMOS \(I_D\)-\(V_{GS}\) characteristics
- Threshold-voltage extraction
- CMOS inverter operation
- NMOS and PMOS output characteristics
- Load-line analysis
- CMOS Voltage Transfer Characteristics (VTC)

---

## 3. Velocity Saturation Effect

### 3.1 Carrier Velocity and Electric Field

When an electric field is applied across the MOSFET channel, electrons move from the source toward the drain.

At low electric-field strengths, the carrier drift velocity increases approximately linearly with the electric field.

At higher electric-field strengths, carrier velocity approaches a maximum value called **saturation velocity**.

This phenomenon is known as velocity saturation.

The low-field relationship between electron drift velocity and electric field is:

$$
v_n=\mu_n E
$$

Where:

- \(v_n\) = Electron drift velocity
- \(\mu_n\) = Electron mobility
- \(E\) = Electric field

A simplified velocity-saturation model is:

$$
v_n=\frac{\mu_n E}{1+\frac{E}{E_c}}
$$

Where:

- \(E_c\) = Critical electric field

At high electric-field strengths:

$$
v_n\approx v_{sat}
$$

The saturation velocity is approximately:

$$
v_{sat}=\mu_n E_c
$$

### 3.2 Velocity Saturation Characteristics

The carrier velocity initially increases with electric field. Beyond the critical electric field, it approaches saturation velocity.

Consequently, increasing the electric field further does not produce a proportional increase in carrier velocity.

This effect becomes particularly important in short-channel MOSFETs.

---

## 4. Long-Channel and Short-Channel MOSFETs

MOSFET characteristics depend on the physical dimensions of the channel.

### 4.1 Long-Channel MOSFET

A long-channel MOSFET has a relatively large channel length.

Its operation can often be described using the conventional long-channel square-law model.

In the low-field region, carrier velocity is approximately proportional to the electric field.

The ideal saturation drain current is:

$$
I_{D(sat)}=
\frac{1}{2}\mu_n C_{ox}
\frac{W}{L}(V_{GS}-V_T)^2
$$

### 4.2 Short-Channel MOSFET

A short-channel MOSFET has a smaller channel length.

The electric field can become stronger for a given drain-to-source voltage because the voltage is distributed across a shorter channel.

As a result, carrier velocity can reach saturation at a lower drain voltage.

The conventional long-channel square-law model becomes less accurate when velocity saturation and other short-channel effects become significant.

### 4.3 Comparison

| Parameter | Long-Channel MOSFET | Short-Channel MOSFET |
|---|---|---|
| Channel length | Larger | Smaller |
| Electric field | Generally lower for comparable bias | Generally higher for comparable bias |
| Carrier velocity | Mobility-controlled over a wider range | Velocity saturation can occur earlier |
| Drain current model | Square-law approximation | Short-channel models required |
| Saturation behaviour | Primarily channel pinch-off in the ideal model | Can be strongly influenced by velocity saturation |

### 4.4 Effect of Width and Length on Drain Current

The drain current of a MOSFET depends on its channel dimensions, particularly the width-to-length ratio.

$$
I_D\propto\frac{W}{L}
$$

For an ideal long-channel device operating in saturation:

$$
I_{D(sat)}=
\frac{1}{2}\mu_n C_{ox}
\frac{W}{L}(V_{GS}-V_T)^2
$$

A larger width-to-length ratio generally increases the drain-current capability under comparable operating conditions.

However, reducing both width and length does not guarantee the same current because short-channel effects, velocity saturation, and device-model parameters also influence the result.

---

## 5. Drain Current Analysis with Velocity Saturation

### 5.1 Long-Channel Drain Current

For an ideal long-channel NMOS transistor operating in saturation:

$$
I_{D(sat)}=
\frac{1}{2}\mu_n C_{ox}
\frac{W}{L}(V_{GS}-V_T)^2
$$

Where:

- \(\mu_n\) = Electron mobility
- \(C_{ox}\) = Gate oxide capacitance per unit area
- \(W\) = Channel width
- \(L\) = Channel length
- \(V_{GS}\) = Gate-to-source voltage
- \(V_T\) = Threshold voltage

### 5.2 Critical Electric Field

The critical electric field is related to saturation velocity and low-field mobility:

$$
E_c=\frac{v_{sat}}{\mu_n}
$$

When the channel electric field approaches or exceeds this value, carrier velocity begins to saturate.

### 5.3 Effect on Drain Current

In long-channel devices, the ideal saturation current has a square-law dependence on gate overdrive voltage:

$$
I_D\propto(V_{GS}-V_T)^2
$$

In short-channel devices, velocity saturation changes this relationship.

The drain current may become approximately linear with gate overdrive over a range of operating conditions:

$$
I_D\propto(V_{GS}-V_T)
$$

This is a simplified qualitative relationship, not a universal replacement for a short-channel device model.

Actual drain current depends on the transistor model, geometry, bias conditions, and process corner.

---

## 6. Practical Experiment 1 — NMOS ID vs VDS Simulation

### Objective

To simulate the relationship between NMOS drain current and drain-to-source voltage using the SKY130 device model.

The experiment studies how drain current changes with drain voltage for different gate-to-source voltage conditions.

### Simulation Principle

For this analysis:

- Gate-to-source voltage is maintained at different fixed values for individual characteristic curves.
- Drain-to-source voltage is swept.
- Drain current is observed for each gate bias.

The resulting graph is known as the NMOS output characteristic.

### Operating Regions

**Linear Region**

When:

$$
V_{GS}>V_T
$$

and

$$
0\leq V_{DS}<V_{GS}-V_T
$$

The drain current increases with drain-to-source voltage.

**Saturation Region**

When:

$$
V_{GS}>V_T
$$

and

$$
V_{DS}\geq V_{GS}-V_T
$$

The ideal long-channel drain current becomes approximately independent of drain voltage.

In practical short-channel devices, velocity saturation and other non-ideal effects influence the shape of the output characteristics.

### Simulation Command

Navigate to the directory containing the netlist:

```bash
cd Day-02
```

Run the simulation:

```bash
ngspice day2_nfet_idvds.spice
```

If the netlist does not execute the analysis automatically, run the appropriate commands inside Ngspice:

```spice
run
```

Use the current and voltage vectors defined in the netlist to generate the drain-current plot.

### Simulation Results

Add your actual netlist and simulation screenshots here.

Example:

```markdown
![NMOS ID vs VDS Netlist](Screenshots/day2_nfet_idvds_netlist.png)

![NMOS ID vs VDS Waveform](Screenshots/day2_nfet_idvds_waveform.png)
```

### Observations

- Drain current increases as gate-to-source voltage increases.
- Different gate bias conditions produce different output characteristic curves.
- Drain current initially increases with drain-to-source voltage in the linear region.
- The transistor approaches saturation as drain voltage increases.
- Velocity saturation can affect the output characteristics of short-channel devices.

---

## 7. Practical Experiment 2 — NMOS ID vs VGS Simulation

### Objective

To study the relationship between NMOS drain current and gate-to-source voltage.

This experiment helps understand how gate voltage controls channel formation and drain current.

### Simulation Principle

For this analysis:

- Drain-to-source voltage is maintained at a fixed value.
- Gate-to-source voltage is swept.
- Drain current is observed as gate voltage changes.

The resulting graph is called the NMOS transfer characteristic.

### Operating Behaviour

When:

$$
V_{GS}<V_T
$$

The transistor operates below threshold. A small subthreshold current may still flow.

When:

$$
V_{GS}>V_T
$$

An inversion channel forms and drain current increases.

The drain current depends on the gate overdrive voltage:

$$
V_{OV}=V_{GS}-V_T
$$

### Simulation Command

```bash
ngspice day2_nfet_idvgs.spice
```

If required, execute the simulation interactively:

```spice
run
```

Generate the plot using the actual drain-current and gate-voltage vectors defined in the testbench.

### Simulation Results

Add your actual netlist and waveform screenshots here.

Example:

```markdown
![NMOS ID vs VGS Netlist](Screenshots/day2_nfet_idvgs_netlist.png)

![NMOS ID vs VGS Waveform](Screenshots/day2_nfet_idvgs_waveform.png)
```

### Observations

- Drain current is controlled by gate-to-source voltage.
- Below threshold, the transistor operates in the subthreshold region.
- As gate voltage increases, channel formation becomes stronger.
- Drain current increases with gate overdrive.
- Short-channel effects can change the relationship between gate voltage and drain current.

---

## 8. Threshold Voltage Extraction

Threshold voltage is an important MOSFET parameter that indicates the onset of strong inversion.

It can be estimated from the NMOS \(I_D\)-\(V_{GS}\) transfer characteristic.

### Graphical Extraction Method

1. Obtain the \(I_D\)-\(V_{GS}\) characteristic from the simulation.
2. Identify the approximately linear portion of the curve in the chosen extraction region.
3. Draw a tangent through this region.
4. Extend the tangent to intersect the \(V_{GS}\) axis.
5. Use the intersection as an estimate of threshold voltage.

The extracted value depends on the selected extraction method, drain bias, device geometry, process corner, and simulation model.

**Simulation Result:**

$$
V_{TH}=\text{To be filled from actual simulation}
$$

Do not use a threshold-voltage value from another device or simulation as your own result.

### Simulation Screenshot

```markdown
![NMOS Threshold Voltage Extraction](Screenshots/day2_threshold_extraction.png)
```

---

## 9. CMOS Voltage Transfer Characteristics

A CMOS inverter is one of the fundamental building blocks of digital integrated circuits.

It consists of:

- One PMOS transistor connected to the positive supply.
- One NMOS transistor connected to ground.
- Both transistor gates connected to the input.
- Both transistor drains connected to the output.

The output is the logical complement of the input.

### 9.1 CMOS Inverter Structure

The input voltage is represented by:

$$
V_{IN}
$$

The output voltage is represented by:

$$
V_{OUT}
$$

The PMOS source is connected to:

$$
V_{DD}
$$

The NMOS source is connected to:

$$
V_{SS}
$$

For a conventional CMOS inverter, \(V_{SS}\) is normally ground.

### 9.2 MOSFET as a Switch

A MOSFET can be approximated as a voltage-controlled switch for understanding digital circuit operation.

**NMOS:**

- Gate sufficiently above source: ON.
- Gate below threshold relative to source: OFF or weak inversion.

**PMOS:**

- Gate sufficiently below source: ON.
- Gate close to source potential: OFF or weak inversion.

An ON MOSFET is not a perfect short circuit. It has finite resistance and its current depends on its operating conditions.

### 9.3 CMOS Inverter Operation

**Case 1: Input LOW**

When the input voltage is LOW:

- PMOS transistor turns ON.
- NMOS transistor turns OFF.
- The output is pulled toward \(V_{DD}\).
- The output voltage becomes approximately HIGH.

$$
V_{IN}\approx 0
$$

$$
V_{OUT}\approx V_{DD}
$$

**Case 2: Input HIGH**

When the input voltage is HIGH:

- NMOS transistor turns ON.
- PMOS transistor turns OFF.
- The output is pulled toward ground.
- The output voltage becomes approximately LOW.

$$
V_{IN}\approx V_{DD}
$$

$$
V_{OUT}\approx 0
$$

### CMOS Inverter Truth Table

| Input | PMOS | NMOS | Output |
|---|---|---|---|
| LOW | ON | OFF | HIGH |
| HIGH | OFF | ON | LOW |

The CMOS inverter produces an output that is the logical complement of its input.

---

## 10. NMOS and PMOS Output Characteristics

The output characteristics of NMOS and PMOS transistors are used to understand the operating points of a CMOS inverter.

Both transistors share the same input and output nodes.

### 10.1 NMOS Voltage Relationships

For the NMOS transistor:

$$
V_{GSN}=V_{IN}-V_{SS}
$$

$$
V_{DSN}=V_{OUT}-V_{SS}
$$

### 10.2 PMOS Voltage Relationships

For the PMOS transistor:

$$
V_{GSP}=V_{IN}-V_{DD}
$$

$$
V_{DSP}=V_{OUT}-V_{DD}
$$

The PMOS terminal voltages are commonly negative under normal inverter operation when referenced using these definitions.

An alternative positive-magnitude convention uses:

$$
V_{SGP}=V_{DD}-V_{IN}
$$

$$
V_{SDP}=V_{DD}-V_{OUT}
$$

### 10.3 Current Relationship

At DC equilibrium, the PMOS and NMOS currents balance at the output node.

Using the same reference direction convention for both drain currents:

$$
I_{DSP}=-I_{DSN}
$$

Equivalently, using current magnitudes:

$$
|I_{DSP}|=|I_{DSN}|
$$

This current balance determines the DC operating point of the inverter.

### 10.4 NMOS Output Characteristics

The NMOS output characteristic represents drain current as a function of drain-to-source voltage for different gate-to-source voltages.

As \(V_{GSN}\) increases, the NMOS drain current generally increases.

The characteristic shows the linear and saturation operating regions.

### 10.5 PMOS Output Characteristics

The PMOS output characteristic represents drain current as a function of drain-to-source voltage for different gate-to-source voltages.

As the magnitude of the PMOS gate-to-source voltage increases, the magnitude of its drain current generally increases.

Care must be taken with voltage and current signs when comparing PMOS and NMOS plots.

### Simulation Screenshots

```markdown
![NMOS Output Characteristics](Screenshots/nmos_output_characteristics.png)

![PMOS Output Characteristics](Screenshots/pmos_output_characteristics.png)

![Combined NMOS and PMOS Characteristics](Screenshots/cmos_combined_characteristics.png)
```

---

## 11. Load-Line Analysis

Load-line analysis is used to determine the DC output voltage of a CMOS inverter for a selected input voltage.

The PMOS and NMOS characteristics are considered together.

For a fixed input voltage, both transistor currents must satisfy the DC current-balance condition.

$$
I_{DSP}+I_{DSN}=0
$$

The corresponding intersection of the NMOS and PMOS characteristics determines the output operating point.

### 11.1 Load-Line Procedure

1. Select a fixed input voltage \(V_{IN}\).
2. Determine the corresponding NMOS gate-to-source voltage.
3. Determine the corresponding PMOS gate-to-source voltage.
4. Obtain the NMOS and PMOS output characteristics.
5. Convert both characteristic curves to a common output-voltage reference.
6. Identify the point where the current-balance condition is satisfied.
7. Record the corresponding output voltage.
8. Repeat the process for different input voltages.

### 11.2 Input Voltages Considered

For an example inverter supply of 2 V, possible input points are:

$$
V_{IN}=0,\ 0.5,\ 1.0,\ 1.5,\ 2.0\text{ V}
$$

The corresponding output voltages should be obtained from the actual characteristic intersections.

### Load-Line Screenshot

```markdown
![CMOS Inverter Load-Line Analysis](Screenshots/cmos_loadline_analysis.png)
```

---

## 12. Voltage Transfer Characteristic (VTC)

The Voltage Transfer Characteristic represents the relationship between the input voltage and output voltage of a CMOS inverter.

$$
V_{OUT}=f(V_{IN})
$$

The VTC curve demonstrates the inverting behaviour of the CMOS circuit.

As the input voltage increases from LOW to HIGH, the output voltage changes from HIGH to LOW.

### 12.1 VTC Operating Regions

**Region 1 — Input LOW**

- PMOS is ON.
- NMOS is OFF.
- Output is approximately \(V_{DD}\).

**Region 2 — Transition Region**

- Both transistors conduct.
- The output voltage changes rapidly with input voltage.
- The inverter switching point lies within this transition region.

**Region 3 — Input HIGH**

- NMOS is ON.
- PMOS is OFF.
- Output is approximately ground.

### 12.2 Switching Threshold

The switching threshold \(V_M\) is the input voltage at which the inverter input and output voltages are equal.

$$
V_{IN}=V_{OUT}=V_M
$$

For an ideal symmetric CMOS inverter, the switching threshold is approximately half the supply voltage.

$$
V_M\approx\frac{V_{DD}}{2}
$$

The exact switching threshold depends on transistor strength, threshold voltages, device dimensions, and operating conditions.

### 12.3 VTC Plot

The final VTC is obtained by plotting the output voltage against the input voltage.

```markdown
![CMOS Inverter Voltage Transfer Characteristic](Screenshots/cmos_vtc.png)
```

### 12.4 VTC Observation Table

Fill this table using the actual simulation results.

| Input Voltage \(V_{IN}\) | Output Voltage \(V_{OUT}\) | PMOS Region | NMOS Region |
|---|---|---|---|
| 0 V | From simulation | ON condition | OFF condition |
| 0.5 V | From simulation | From simulation | From simulation |
| 1.0 V | From simulation | From simulation | From simulation |
| 1.5 V | From simulation | From simulation | From simulation |
| 2.0 V | From simulation | OFF condition | ON condition |

**Observation:** As the input voltage increases from LOW to HIGH, the output voltage decreases from HIGH to LOW, confirming the inverting behaviour of a CMOS inverter.

The transistor operating regions at intermediate input voltages must be determined from the actual bias conditions, rather than assumed from the input voltage alone.

---

## 13. Simulation Folder Structure

A suggested folder structure for Day 02 is:

```text
CMOS_and_SPICE/
│
├── Day-01/
│   ├── README.md
│   └── ...
│
└── Day-02/
    ├── README.md
    │
    ├── day2_nfet_idvds.spice
    ├── day2_nfet_idvgs.spice
    │
    └── Screenshots/
        ├── day2_nfet_idvds_netlist.png
        ├── day2_nfet_idvds_waveform.png
        ├── day2_nfet_idvgs_netlist.png
        ├── day2_nfet_idvgs_waveform.png
        ├── day2_threshold_extraction.png
        ├── nmos_output_characteristics.png
        ├── pmos_output_characteristics.png
        ├── cmos_combined_characteristics.png
        ├── cmos_loadline_analysis.png
        └── cmos_vtc.png
```

Replace the example image filenames with the exact filenames uploaded to your repository.

---

## 14. Key Learnings

Through Day 02, I studied:

- The relationship between carrier velocity and electric field.
- The physical meaning of velocity saturation.
- Differences between long-channel and short-channel MOSFETs.
- The influence of transistor width and length on drain current.
- NMOS drain-current versus drain-voltage characteristics.
- NMOS drain-current versus gate-voltage characteristics.
- Graphical estimation of threshold voltage.
- Complementary operation of NMOS and PMOS transistors.
- CMOS inverter switching behaviour.
- NMOS and PMOS output characteristics.
- DC current balance and load-line analysis.
- CMOS inverter Voltage Transfer Characteristics.

---

## 15. Conclusion

Day 02 connected MOSFET device physics with practical SPICE simulation and CMOS inverter analysis.

The study of velocity saturation helped explain how short-channel MOSFETs differ from conventional long-channel devices.

NMOS \(I_D\)-\(V_{DS}\) and \(I_D\)-\(V_{GS}\) characteristics provided insight into the relationship between terminal voltages and drain current. Threshold-voltage extraction further connected the simulated transfer characteristics with MOSFET operation.

The CMOS inverter study demonstrated the complementary switching behaviour of NMOS and PMOS transistors.

Finally, load-line analysis and current balance provided a method for determining inverter operating points and constructing the Voltage Transfer Characteristic.

These concepts form an important foundation for transistor-level CMOS circuit design and VLSI analysis.

---

**Course:** CMOS Circuit Design and SPICE Simulations using SKY130

**Day:** 02 — Velocity Saturation and CMOS Voltage Transfer Characteristics

**Technology:** SkyWater SKY130 PDK

**Simulator:** Ngspice

**Repository:** CMOS_and_SPICE
