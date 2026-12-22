# Lab 3 — MOSFET Switching and Load Driving

**MECA-213 · Electronics for Mechatronic Systems**  
Rochester Institute of Technology · Spring 2027

## Introduction

A camera on an inspection line has a small heater that keeps condensation off its window. The heater runs from a 5 V supply. On a cool morning it needs full power, but once the window is clear, half power is enough. How can a controller with just two output levels, 0 V and 5 V, deliver half power?

You will use a 100 Ω resistor to model the heater. First, you will test a switch with an LED and compare two ways to drive the heater. Then you will control heating power with pulses and investigate how quickly a switch can respond.

**Learning objectives**

- Identify the gate, drain, and source of an N-channel MOSFET.
- Compare the steady-state drive requirements of a BJT and a MOSFET under the same load.
- Relate pulse-width modulation (PWM) to average power and root-mean-square (RMS) voltage.
- Use gate and drain waveforms to explain how gate resistance affects switching speed.

## Write-Up

> **✏️ Every item that begins with a pencil must appear in your lab report.** Submit one report per team. Use **R1–R8** as your checklist. Give units, show sample calculations, and label both traces on your oscilloscope image.

✏️ **R1 · Title and introduction.** Include the lab title, names, section, and date. Describe the heater’s two operating conditions and explain why a controller might use a separate transistor to switch the heater.

**Results.** Complete R2–R7 as you work. Save the two data tables and one oscilloscope image before taking the circuit apart.

✏️ **R8 · Heater design.** Choose a transistor, a drive resistance, and a PWM duty cycle for half power. Use one finding each from P2, P3, and P4 to justify your choices. Explain why a switch that works well with a steady input might perform poorly with short pulses.

## Pre-lab Requirements

Review the 2N3904 low-side switch from Lab 2. Compare the lead orders in Figures 1 and 3. Predict the current and power in a 100 Ω resistor connected directly across 5 V.

## Parts, Tools, and Supplies Required

- 1 × 2N7000 N-channel MOSFET
- 1 × 2N3904 NPN transistor
- 1 × IRLZ44N N-channel power MOSFET
- 1 × red LED
- 1 × 100 Ω power resistor from the lab kit
- 1 × 470 Ω, 1 × 820 Ω, 1 × 10 kΩ, and 1 × 100 kΩ resistor

<!-- page -->

## P1 · The 2N7000 as a Low-Side Switch

In Lab 2, a base current controlled a bipolar junction transistor (BJT). A metal-oxide-semiconductor field-effect transistor (MOSFET) responds to the voltage between its **gate (G)** and **source (S)**. With S at 0 V, measuring G relative to 0 V gives **VGS**.

![Front and perspective views of the 2N7000 with the flat face toward the reader and leads down in source, gate, drain order.](assets/2n7000.svg)

*Figure 1. The 2N7000 with its flat face toward you and leads pointing down.*

### 1.1 · LED circuit

With the **DC power supply output off**, set **5.00 V** and a **200 mA** current limit. Use the negative terminal as **0 V**. Leave the function generator disconnected until P3.

![Complete LED switch. The LED and 470 Ω resistor connect +5 V to the drain. A 100 Ω resistor connects IN to G, and a 10 kΩ resistor connects G to 0 V.](assets/led-switch.svg)

*Figure 2. The 2N7000 switches the LED. IN is the free end of the 100 Ω resistor.*

1. Connect S to 0 V. Connect +5 V through **470 Ω** to the LED anode. Connect the LED cathode to the **drain (D)**.
2. Connect **10 kΩ** from G to 0 V and **100 Ω** from G to **IN**. Leave IN disconnected. The 10 kΩ resistor pulls the gate toward 0 V when no signal is present.

### 1.2 · Gate voltage test

1. Set the digital multimeter to DC volts. Use the voltage and common inputs throughout the lab. Place the black lead at 0 V and the red lead at G. Enable the DC power supply output. Read VGS and observe the LED.
2. Turn off the DC power supply output. Connect IN to +5 V. Enable the DC power supply output and repeat the observations. Turn off the DC power supply output before changing any connections.

✏️ **R2 · Gate control.** Report VGS and the LED state with IN disconnected and with IN at +5 V. What could happen if you remove the pull-down resistor and try connecting IN and then disconnecting it?

<!-- page -->

## P2 · BJT and MOSFET Comparison

Both switches will drive the same **100 Ω load**. You will increase the resistance between the control input and each transistor, then measure how much current the load still receives. Use steady DC for all four tests.

![Front views with leads down. The 2N3904 has emitter, base, collector from left to right. The IRLZ44N has gate, drain, source and its metal tab is the drain.](assets/pinouts.svg)

*Figure 3. Front views of the two switches. The metal tab of the IRLZ44N is connected to D.*

### 2.1 · Base drive of the 2N3904

> **Before changing the circuit**, turn off the DC power supply output. If the DC power supply enters constant-current mode (CC) or a component gets hot, turn off the output and check the circuit with the instructor.

![Full 2N3904 circuit. The 100 Ω load connects +5 V to C. E goes to 0 V. IN is tied to +5 V, with 10 kΩ from IN to 0 V and RB from IN to B.](assets/bjt-dc.svg)

*Figure 4. BJT test circuit. Only RB changes between the two readings.*

1. Remove the P1 circuit. Use the **100 Ω power resistor** as the load from +5 V to the collector **C**. Connect the emitter **E** to 0 V. Keep the 470 Ω resistor and LED aside.
2. Connect **IN** to +5 V and **10 kΩ** from IN to 0 V. For the rest of the lab, this pull-down stays on the **input side** of the drive resistor. Connect **820 Ω** from IN to the base **B** as RB.
3. Enable the DC power supply output. Keep the black digital multimeter lead at 0 V. Touch the red lead to B and then C. Use **VB** and **VC** for the first row of R3 on the next page.
4. Turn off the DC power supply output. Replace only RB with **100 kΩ**. Enable the DC power supply output, repeat the two readings, then turn off the DC power supply output.

**Check your reasoning.** The load voltage is 5.00 V − VC. When VC rises, does the heater receive more or less current?

<!-- page -->

### 2.2 · Gate drive of the IRLZ44N

Keep the load, the +5 V connection to IN, and the 10 kΩ pull-down in place. The IRLZ44N has a different lead order from the 2N3904. Use Figure 3 to identify each terminal.

![Full IRLZ44N circuit with 100 Ω from +5 V to D and source at 0 V. IN is tied to +5 V. The pull-down is at IN, before RG.](assets/mosfet-dc.svg)

*Figure 5. MOSFET test circuit. The 10 kΩ pull-down connects to IN so it does not form a voltage divider with RG.*

1. With the **DC power supply output off**, remove the 2N3904. Connect **D** to the load and **S** to 0 V. Keep the metal tab clear of other conductors. Connect **820 Ω** from IN to **G** as RG.
2. Enable the DC power supply output. Measure **VG** and **VD** relative to 0 V after the readings settle.
3. Turn off the DC power supply output. Replace RG with **100 kΩ**. Enable the DC power supply output and repeat the readings. Turn off the DC power supply output. Disconnect the digital multimeter and **remove the link from IN to +5 V**.

### 2.3 · Load current and control current

Use **Vout = VC** for the BJT and **Vout = VD** for the MOSFET. The 100 Ω load acts as a current sensor. Use voltages in volts and resistances in ohms.

- **Load current (mA) = 1,000 × (5.00 − Vout) / 100**
- **BJT base current (mA) = 1,000 × (5.00 − VB) / RB**

✏️ **R3 · DC measurements.** Complete the table. Below the table, calculate base current for both BJT tests. Show one sample calculation for each type of current.

| Device | RB or RG | VB or VG (V) | VC or VD (V) | Load current (mA) |
| --- | ---: | ---: | ---: | ---: |
| 2N3904 | 820 Ω | | | |
| 2N3904 | 100 kΩ | | | |
| IRLZ44N | 820 Ω | | | |
| IRLZ44N | 100 kΩ | | | |

✏️ **R4 · Effect of drive resistance.** Compare the two ON-state voltage drops at 820 Ω. Which switch maintained its load current at 100 kΩ? Use the drops across RB and RG to explain the difference in steady drive current.

**Measurement note.** The digital multimeter draws a small current at G. A slight drop across 100 kΩ may come from the meter. A reading near 0 V at D is sufficient for the load-current calculation.

<!-- page -->

## P3 · PWM Power Control

Pulse-width modulation changes how long the heater receives power in each cycle. The function generator will drive the gate. The DC power supply will provide current to the heater through the 100 Ω load branch.

### 3.1 · Switching from DC to PWM

> **Disconnect IN from +5 V before attaching the function generator.** Keep the DC power supply output and function generator output off while wiring. Both oscilloscope ground clips must connect to 0 V.

![Complete PWM circuit. Function generator HI drives IN, LOW returns to 0 V, 10 kΩ connects IN to ground, and RG connects IN to the gate. CH1 probes G and CH2 probes D. The load is between +5 V and D.](assets/pwm-drive.svg)

*Figure 6. Complete circuit for P3 and P4. Start with RG = 820 Ω. The 100 Ω load stays connected to +5 V.*

1. Restore **RG to 820 Ω**. Keep the 10 kΩ resistor from IN to 0 V. Connect function generator HI to IN and LOW to 0 V.
2. Set the function generator load to **High Z** first. Select **Pulse**, **1.00 kHz**, **50% duty cycle**, **0 V low** and **5 V high**. Alternatively, use **5 Vpp** with a **+2.5 V offset**.
3. Connect oscilloscope channel 1 (CH1) to **G** and channel 2 (CH2) to **D**. Use 10× probes with matching channel settings, DC coupling, 2 V/div and 200 µs/div. Trigger on a rising CH1 edge near 2.5 V.
4. Enable the function generator output. Verify that CH1 swings from about 0 V to 5 V. If it does not, turn off the function generator output and check the settings. Once verified, enable the DC power supply output at **5.00 V**.

### 3.2 · Pulse timing

![Measure high time between a rising and falling edge, and period between consecutive rising edges.](assets/pulse.svg)

*Figure 7. Measure high time tH and period T at the same voltage level. The example shows how to count divisions.*

Read **tH** and **T** from CH1 at the 50% setting. Calculate **duty cycle (%) = 100 × tH / T** for R5. Look at CH2 while CH1 is high. The voltage across the heater is **5.00 V − VD**.

<!-- page -->

### 3.3 · Power delivered to the heater

A resistor converts electrical power into heat. For an ideal switch, the load alternates between 5 V and 0 V. Average power depends on how much of each period the heater spends in each state.

![At 50 percent duty cycle, the ideal load voltage alternates between zero and 5 V while the load power alternates between zero and 0.25 W.](assets/power.svg)

*Figure 8. Ideal load voltage and instantaneous power at 50% duty cycle. CH2 measures the drain voltage, which falls when the load voltage rises.*

1. Keep the frequency at 1 kHz. At **50%**, read the **actual output current** on the DC power supply after it settles. Use the current readback, not the 200 mA limit. Leave the digital multimeter disconnected.
2. Change only the duty cycle to **25%**, then **75%**. Take one DC power supply current reading at each setting. If the function generator uses pulse width, use 250 µs, 500 µs, and 750 µs for 25%, 50%, and 75%.
3. Return to **50%**. Turn off the DC power supply output and the function generator output. Keep the circuit and probes in place for P4.

Use the duty fraction **d** in the equations below. For example, 25% gives d = 0.25.

- **Ideal heater power (mW) = 1,000 × d × (5.00 V)² / 100 Ω**
- **Measured branch input power (mW) = 5.00 × average DC power supply current (mA)**

The second value includes the power lost in the MOSFET. It estimates heater power when switch loss is small. The function generator supplies the gate drive separately. If the current display fluctuates, use a representative reading and note the variation.

✏️ **R5 · Duty cycle and power.** Include tH, T, and your calculated duty cycle at the 50% setting. Complete the table using all three current readings. Show one calculation for each power column. How closely does input power follow duty cycle?

| Duty cycle | DC power supply current (mA) | Ideal heater power (mW) | Branch input power (mW) |
| ---: | ---: | ---: | ---: |
| 25% | | | |
| 50% | | | |
| 75% | | | |

✏️ **R6 · Average and RMS voltage.** At 50% duty cycle, the ideal average load voltage is 2.50 V. Calculate the power predicted by squaring that average and dividing by 100 Ω. Compare it with R5. Use **VRMS = 5.00 × √d** to repeat the calculation. Why does RMS voltage predict heating correctly?

<!-- page -->

## P4 · MOSFET Switching Characteristics

With a steady input, the MOSFET gate needs very little current once it has charged. Each PWM transition requires charge to move again. Increasing RG limits this charging current. You will use the IRLZ44N’s own gate capacitance to observe the effect.

### 4.1 · Gate charging and drain response

Use **Figure 6** without changing the load or probe positions. For both trials, use **100 Hz** and **50% duty cycle**. The longer pulse gives the gate time to settle. Keep the 0 V and 5 V levels from P3.

1. Confirm **RG = 820 Ω**. Set both oscilloscope channels to 1 V/div with their 0 V markers one division above the bottom. Trigger on a rising CH1 edge near 2.5 V. Start at **1 ms/div**.
2. Enable the function generator output, check CH1, then enable the DC power supply output. Center one rising CH1 edge. Try **2 µs/div** and adjust until you see CH1 cross both 1 V and 4 V.
3. Count the horizontal divisions between those crossings. Multiply by the time per division. Watch what happens to CH2 over the same interval. If the edge occupies less than one division, report an upper bound using that division.
4. Turn off the **DC power supply output** and the **function generator output**. Replace only RG with **100 kΩ**. Repeat the test at 100 Hz. Start at 1 ms/div, then try **100 µs/div**. Save one image showing both traces and the time scale.

![Illustrative gate voltage rising through 1 and 4 V as the drain falls. The interval is measured on the gate trace only.](assets/gate-rise.svg)

*Figure 9. Example turn-on waveforms. Use the two marked gate crossings to compare elapsed time at different horizontal scales.*

✏️ **R7 · Switching speed.** Include the 100 kΩ image and label G and D. Report the 1 V to 4 V gate transition time for each RG. Describe how the drain responds as the gate charges. Why did changing RG have a different effect here than in P2?

**Optional frequency check.** With RG still at 100 kΩ, return to 1 kHz and 50% duty cycle. Use 200 µs/div. Compare the gate and drain levels with P3. Does the gate still have time to charge and discharge fully during each cycle?

Turn off the **DC power supply output** and the **function generator output**. Complete R8 using your results from P2–P4.

<!-- page -->

## Before You Leave

1. Confirm that both the DC power supply output and the function generator output are off. Disconnect the instruments. Allow the load resistor to cool before handling it.
2. Check the four rows of R3, the three current readings in R5, and the two transition times and image in R7.
3. Return the 2N7000 and 2N3904 to separate drawers. Return the IRLZ44N and the 100 Ω power resistor to the lab kit. Clear the bench.

## Frequently Asked Questions

### The LED stays on with IN disconnected

Turn off the DC power supply output. Verify the 2N7000 lead order in Figure 1. Reversing D and S can let current pass through the internal diode. Check that the 10 kΩ resistor connects G to 0 V in P1.

### The gate voltage collapses with 100 kΩ in P2

Turn off the DC power supply output. Find both ends of the 10 kΩ pull-down. In P2–P4 it goes from **IN to 0 V**. If you leave it at G as in P1, it forms a voltage divider with RG. In P2, verify that IN is at +5 V. Remove that connection before P3.

### The gate waveform is twice the expected amplitude

Turn off the DC power supply output and the function generator output. Check the function generator’s **High Z** setting before re-entering the voltage levels. A 50 Ω load setting can double the expected voltage into a high-impedance input. Match the 10× probe and oscilloscope settings.

### The drain trace looks inverted

When the MOSFET conducts, it pulls D toward 0 V. Almost the entire 5 V then appears across the heater. A low CH2 reading corresponds to a high heater voltage. Keep the CH2 ground clip at 0 V.

### The two gate transitions look equally fast

Check the time per division for each test. The same number of divisions represents different elapsed times at different settings. Verify that you changed the resistor between IN and G. You may use the oscilloscope time cursors to compare the two crossings.

### The current display is close to zero

Verify that the DC power supply output is enabled, the load connects to +5 V, and the gate is receiving pulses. Check whether the display is in amperes or milliamperes. Turn off both outputs before correcting connections.

## References

- [onsemi · 2N7000 data sheet](https://www.onsemi.com/download/data-sheet/pdf/2n7000-d.pdf)
- [Diotec · 2N3904 data sheet](https://diotec.com/request/datasheet/2n3904.pdf)
- [Infineon · IRLZ44N data sheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-irlz44n-datasheet-en.pdf)
- [Keysight · Function generator output load termination](https://helpfiles.keysight.com/BenchVueSoftware_HDML5HelpFiles/USBModular/FGApp/English/Content/Configure%20Waveforms/Output%20Load%20Termination.htm)

---

[← Lab 2](../Lab02/README.md) · [Table of Contents](../README.md) · [Lab 4 →](../Lab04/README.md)
