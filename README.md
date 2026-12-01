# Voltage Regulation, ADC/DAC & Device Characterization Labs

Technical summary of hands-on hardware laboratory experiments completed in the **BS in Electronic Systems** program at **IIT Madras**.

---

## 1. Zener Diode Voltage Regulator (Diode & Analog Electronics Lab)
- **Objective:** Design and test a shunt Zener voltage regulator on a breadboard under varying input voltages (**line regulation**) and varying load currents (**load regulation**).
- **Key Design Equations:**
  - Series current-limiting resistor sizing:
    $$R_S \le \frac{V_{in,\min} - V_Z}{I_{Z,\min} + I_{L,\max}}$$
  - Power rating check for resistor and Zener diode:
    $$P_{Z,\max} = V_Z \cdot \left(\frac{V_{in,\max} - V_Z}{R_S} - I_{L,\min}\right)$$
- **Observations:** Verified the operating boundary where the Zener falls out of reverse breakdown if load current exceeds design limits or input voltage drops below knee threshold.

---

## 2. ADC & DAC Signal Conversion (Analog & Electronics Lab)
- **Objective:** Construct and test basic Analog-to-Digital (ADC) and Digital-to-Analog (DAC) conversion circuits.
- **Core Concepts Applied:**
  - Quantization step / LSB resolution: $\text{LSB} = \frac{V_{\text{ref}}}{2^N}$
  - Verified digital-to-analog step output linearity and analog-to-digital conversion levels using laboratory measurement setups.

---

## 3. Semiconductor Device Characterization & Digital Logic Testing
- **BJT & MOSFET Characterization:** Measured $I_C\text{--}V_{CE}$ and $I_D\text{--}V_{DS}$ output curves across cutoff, triode/linear, and saturation/active operating regions.
- **Digital Logic Testing:** Built and debugged combinational and sequential logic circuits on hardware test setups.
