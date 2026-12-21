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

Since dynamic power is proportional to the square of the supply voltage, reducing $V_{DD}$ significantly reduces dynamic power consumption.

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

**Simulation waveform**
<img width="943" height="963" alt="Screenshot 2026-12-21 080133" src="https://github.com/user-attachments/assets/2f7ccca2-14a6-4d65-be9a-4efd3a8b0559" />
<img width="1915" height="1083" alt="Screenshot 2026-12-21 080610" src="https://github.com/user-attachments/assets/0eccfc0e-c96f-45b1-a39c-abff4d9a8941" />

## 3. Experiment 2 – Device Variation (D5SK2)

Device variations occur during semiconductor fabrication and can affect transistor dimensions and electrical characteristics. These variations influence transistor drive strength and CMOS inverter performance.

### 3.1 Etching Process Variation

The etching process determines the physical dimensions of a transistor. Variations during fabrication can change the effective channel width ($W$) and channel length ($L$).

The transistor aspect ratio is:

$$
\text{Aspect Ratio} = \frac{W}{L}
$$

For a simplified long-channel MOSFET operating in saturation:

$$
I_D = \frac{1}{2}\mu C_{ox}
\frac{W}{L}(V_{GS}-V_T)^2
$$

where:

- $\mu$ – Carrier mobility
- $C_{ox}$ – Gate oxide capacitance per unit area
- $W$ – Channel width
- $L$ – Channel length
- $V_{GS}$ – Gate-to-source voltage
- $V_T$ – Threshold voltage

Changes in channel dimensions affect transistor drive current and can influence the inverter switching threshold.

### 3.2 Gate Oxide Thickness Variation

Gate oxide thickness affects the capacitance between the transistor gate and channel.

The gate oxide capacitance per unit area is:

$$
C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}
$$

where:

- $\varepsilon_{ox}$ – Oxide permittivity
- $t_{ox}$ – Gate oxide thickness

- **Thinner oxide:** Higher gate oxide capacitance.
- **Thicker oxide:** Lower gate oxide capacitance.

These changes influence transistor characteristics and inverter switching behavior.

### 3.3 NGSpice Simulation – Device Variation

NGSpice simulations are used to investigate the effect of device parameter variations on CMOS inverter VTC characteristics.

**Key observations:**

- Channel dimension variations affect transistor drive strength.
- Gate oxide thickness variations affect gate capacitance.
- Stronger NMOS operation generally shifts the inverter switching threshold lower.
- Stronger PMOS operation generally shifts the inverter switching threshold higher.

**Simulation waveform**
<img width="682" height="890" alt="Screenshot 2026-12-21 162528" src="https://github.com/user-attachments/assets/44c475de-1760-424b-ad74-9e2b946006e6" />
<img width="1917" height="1043" alt="Screenshot 2026-12-21 164513" src="https://github.com/user-attachments/assets/fa2627ea-ccf0-47b0-8cf4-98ffd6912f0b" />

## 4. Key Learnings

- Studied the effect of supply voltage variations on CMOS inverter behavior.
- Understood the relationship between supply voltage and dynamic power consumption.
- Examined the advantages and disadvantages of low-voltage operation.
- Learned how etching variations affect transistor dimensions.
- Understood the influence of gate oxide thickness on gate capacitance.
- Analyzed how NMOS and PMOS strength variations affect inverter switching behavior.
- Explored CMOS inverter robustness using NGSpice and SKY130 device models.

## 5. Conclusion

Day 05 demonstrated how power supply and device variations influence CMOS inverter performance. Understanding these variations is essential for evaluating transistor behavior, power consumption, and the robustness of CMOS circuits.

---

**Tools Used:** NGSpice | SKY130 PDK | Linux
