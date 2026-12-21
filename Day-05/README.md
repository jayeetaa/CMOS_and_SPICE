# CMOS and SPICE — Day 05
## CMOS Inverter Robustness: Power Supply and Device Variations

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130  
**Technology:** SkyWater SKY130 PDK  
**Simulator:** NGSpice  
**Analysis:** DC Sweep and Voltage Transfer Characteristics (VTC)

---

## 1. Introduction

Day 05 focuses on understanding how **power supply variations and device variations** affect the performance of a CMOS inverter.

The study is divided into two experiments:

1. **Power Supply Variation:** Evaluating inverter behavior at different supply voltages.
2. **Device Variation:** Understanding the effects of transistor dimensions and gate oxide thickness on inverter characteristics.

## 2. Experiment 1 – Power Supply Variation (D5SK1)

### 2.1 Understanding Supply Voltage Variation

The dynamic power consumption of a CMOS circuit is:

$$
P_{dynamic} = \alpha C_L V_{DD}^{2} f
$$

where $\alpha$ is the switching activity, $C_L$ is the load capacitance, $V_{DD}$ is the supply voltage, and $f$ is the operating frequency.

Since dynamic power depends on the square of the supply voltage, reducing $V_{DD}$ reduces power consumption.

### 2.2 Advantages and Disadvantages of Low Supply Voltage

**Advantages**
- Lower dynamic power consumption.
- Reduced switching energy.
- Improved energy efficiency.

**Disadvantages**
- Reduced transistor drive current.
- Increased propagation delay.
- Potential reduction in noise margins.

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

**Objective:** Compare the inverter Voltage Transfer Characteristics (VTC) at different supply voltages and understand how supply scaling affects inverter operation.

**Simulation waveform**

_Add your supply variation VTC plot here._

## 3. Experiment 2 – Device Variation (D5SK2)

Device variations occur during semiconductor fabrication. They can change transistor dimensions and electrical properties, affecting the performance of a CMOS inverter.

### 3.1 Etching Process Variation

The etching process determines the physical dimensions of a transistor. Variations during etching can change the effective channel width and channel length.

The transistor aspect ratio is:

$$
\frac{W}{L}
$$

For a simplified long-channel MOSFET operating in saturation:

$$
I_D = \frac{1}{2}\mu C_{ox}
\frac{W}{L}(V_{GS}-V_T)^2
$$

A change in $W/L$ affects transistor drive current and can shift the inverter switching threshold.

### 3.2 Gate Oxide Thickness Variation

Gate oxide thickness affects the capacitance between the transistor gate and channel.

The oxide capacitance per unit area is:

$$
C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}
$$

where $\varepsilon_{ox}$ is the oxide permittivity and $t_{ox}$ is the oxide thickness.

- Thinner oxide increases gate oxide capacitance.
- Thicker oxide decreases gate oxide capacitance.

These changes influence transistor characteristics and inverter switching behavior.

### 3.3 NGSpice Simulation – Device Variation

NGSpice is used to study the effect of device parameter variations on CMOS inverter VTC characteristics.

**Important observations:**

- Changes in channel dimensions affect transistor drive strength.
- Changes in oxide thickness affect gate capacitance.
- Stronger NMOS operation generally shifts the inverter switching threshold lower.
- Stronger PMOS operation generally shifts the inverter switching threshold higher.

**Simulation waveform**

_Add your device variation VTC plot here._

## 4. Key Learnings

- Understood the effect of supply voltage variation on CMOS inverter behavior.
- Studied the relationship between supply voltage and dynamic power.
- Learned the advantages and disadvantages of low-voltage operation.
- Understood how etching variations affect transistor dimensions.
- Studied the effect of gate oxide thickness on gate capacitance.
- Analyzed how NMOS and PMOS strength variations influence inverter switching behavior.
- Explored CMOS inverter robustness using NGSpice and SKY130.

## 5. Conclusion

Day 05 demonstrated how power supply and device variations influence CMOS inverter performance. The study of these variations helps in understanding power consumption, transistor behavior, and the robustness of CMOS circuits under different operating conditions.

---

**Tools:** NGSpice | SKY130 PDK | Linux
