# CMOS and SPICE — Day 05
## CMOS Inverter Robustness: Power Supply and Device Variations

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130  
**Technology:** SkyWater SKY130 PDK  
**Simulator:** NGSpice  
**Analysis:** DC Sweep and Voltage Transfer Characteristics (VTC)

---

## 1. Introduction

Day 05 focuses on evaluating CMOS inverter robustness under **power supply and device variations** using NGSpice and the SKY130 PDK.

The study covers two experiments:

- **D5SK1:** CMOS inverter robustness under power supply variations.
- **D5SK2:** CMOS inverter robustness under device variations.

## 2. Experiment 1 – Power Supply Variation (D5SK1)

### 2.1 Effect of Supply Voltage

The dynamic power consumption of a CMOS circuit is:

$$
P_{\text{dynamic}} = \alpha C_L V_{DD}^{2} f
$$

where:

- $\alpha$ – Switching activity factor
- $C_L$ – Load capacitance
- $V_{DD}$ – Supply voltage
- $f$ – Operating frequency

Since dynamic power is proportional to the square of the supply voltage, reducing $V_{DD}$ reduces dynamic power consumption.

### 2.2 Advantages and Disadvantages of Low Supply Voltage

**Advantages**
- Lower dynamic power consumption.
- Reduced switching energy.
- Improved energy efficiency.

**Disadvantages**
- Reduced transistor drive current.
- Increased propagation delay.
- Possible reduction in noise margins.

### 2.3 NGSpice Simulation – Supply Variation

The CMOS inverter is simulated at different supply voltages using DC sweep analysis.

**Simulation parameters**

| Parameter | Value |
|---|---:|
| PMOS width | 1 µm |
| NMOS width | 0.36 µm |
| Channel length | 0.15 µm |
| Load capacitance | 50 fF |
| Temperature | 27°C |
| Supply voltage | 0.8 V – 1.8 V |

**Objective:** Compare the inverter Voltage Transfer Characteristics (VTC) at different supply voltage levels and study the effect of supply scaling on inverter behavior.

**Simulation waveforms**

<img width="943" height="963" alt="Supply variation simulation" src="https://github.com/user-attachments/assets/2f7ccca2-14a6-4d65-be9a-4efd3a8b0559" />

<img width="1915" height="1083" alt="Supply variation VTC" src="https://github.com/user-attachments/assets/0eccfc0e-c96f-45b1-a39c-abff4d9a8941" />

## 3. Experiment 2 – Device Variation (D5SK2)

Device variations occur during semiconductor fabrication and can affect transistor dimensions and electrical characteristics. This experiment examines the effects of **etching process variations and gate oxide thickness variations** on CMOS inverter behavior.

### 3.1 Etching Process Variation

During fabrication, the etching process determines the physical dimensions and placement of transistor gates.

Variations in the etching process can cause the actual gate position to differ from its ideal position.

**Gate placement conditions:**

- **Ideal Mask:** The gate is positioned at the center of the intended channel region.
- **Actual Mask:** The gate position is shifted from its ideal location.
- **Gate Shifted Towards the End:** The gate is displaced towards one end of the channel region, resulting in unequal effective channel lengths on either side.

These variations change the effective transistor geometry and can affect channel characteristics, drive current, and inverter performance.

The transistor aspect ratio is:

$$
\frac{W}{L}
$$

For a simplified long-channel MOSFET operating in saturation:

$$
I_D = \frac{1}{2}\mu C_{ox}
\frac{W}{L}(V_{GS}-V_T)^2
$$

A change in effective channel dimensions can influence the transistor current and the switching characteristics of the CMOS inverter.

### 3.2 Gate Oxide Thickness Variation

Gate oxide thickness influences the electrical characteristics and drive strength of MOS transistors.

The gate oxide capacitance per unit area is:

$$
C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}
$$

where:

- $\varepsilon_{ox}$ – Oxide permittivity
- $t_{ox}$ – Gate oxide thickness

- **Thinner oxide:** Increases gate oxide capacitance.
- **Thicker oxide:** Decreases gate oxide capacitance.

Changes in oxide thickness can affect transistor drive strength and therefore alter the balance between PMOS and NMOS devices.

**Device strength combinations studied:**

- **Strong PMOS – Weak NMOS:** The PMOS has greater drive strength relative to the NMOS, shifting the inverter switching threshold towards a higher input voltage.
- **Weak PMOS – Weak NMOS:** Both transistors have reduced drive strength. Their relative strengths determine the switching threshold, while their reduced drive capabilities can affect inverter performance.

### 3.3 NGSpice Simulation – Device Variation

NGSpice simulations are used to investigate the effects of etching and gate oxide variations on CMOS inverter characteristics.

**Key observations:**

- Gate placement variations affect effective channel geometry.
- Changes in effective channel dimensions influence transistor drive current.
- Gate oxide thickness affects gate capacitance and transistor characteristics.
- The relative strength of PMOS and NMOS devices influences the inverter switching threshold.

**Simulation waveforms**

<img width="682" height="890" alt="Device variation simulation" src="https://github.com/user-attachments/assets/44c475de-1760-424b-ad74-9e2b946006e6" />

<img width="1917" height="1043" alt="Device variation VTC" src="https://github.com/user-attachments/assets/fa2627ea-ccf0-47b0-8cf4-98ffd6912f0b" />

## 4. Key Learnings

- Studied the effect of supply voltage variations on CMOS inverter behavior.
- Understood the relationship between supply voltage and dynamic power consumption.
- Examined the advantages and disadvantages of low-voltage operation.
- Understood ideal and actual gate placement in the etching process.
- Studied how gate misalignment affects effective channel dimensions.
- Learned how gate oxide thickness influences transistor characteristics.
- Examined the effects of different PMOS and NMOS drive strength combinations.
- Explored CMOS inverter robustness using NGSpice and SKY130 device models.

## 5. Conclusion

Day 05 explored CMOS inverter robustness under power supply and device variations. Through NGSpice simulations, the effects of supply voltage scaling, gate placement variations, and gate oxide thickness on transistor and inverter characteristics were studied.

Understanding these variations is important for evaluating CMOS circuit performance and designing reliable integrated circuits.

---

**Tools Used:** NGSpice | SKY130 PDK | Linux
