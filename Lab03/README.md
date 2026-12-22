# Lab 3 — MOSFET Switching and Load Driving

**MECA-213 · Electronics for Mechatronic Systems**  
Rochester Institute of Technology · Spring 2027

## Introduction

A small conveyor carries parts past an inspection camera. The operator wants the belt to move quickly between parts and slowly as each part passes the camera. The controller can produce 5 V pulses, but it cannot supply the current needed to turn the motor. How can the same 5 V signal command two different speeds?

You will test a metal-oxide-semiconductor field-effect transistor (MOSFET) with an LED, then use a power MOSFET to drive a brushed DC motor. You will vary the width of the control pulses and follow the motor current just after the MOSFET turns off.

**Learning objectives**

- Identify the gate, drain, and source of two N-channel MOSFETs.
- Explain how a gate voltage controls current through a load.
- Measure pulse width and period, then relate duty cycle to motor behavior.
- Trace the path of motor current during switching and explain how a flyback diode protects the MOSFET.

## Write-Up

> **✏️ Every item that begins with a pencil must appear in your lab report.** Submit one report per team. Use **R1–R8** as your checklist. Include units and label the traces on your oscilloscope image.

✏️ **R1 · Title and introduction.** Include the lab title, names, section, and date. Describe the conveyor problem. Identify the device that provides the control signal and the device that supplies power to the motor in this lab.

**Results.** Complete R2–R7 as you work. Save one photo of the motor circuit and one oscilloscope image before disassembly.

✏️ **R8 · Design recommendation.** Choose tested settings for travel and inspection. Justify them with your observations. If only one setting worked, explain the limitation. How would you verify belt speed on a loaded conveyor?

## Pre-lab Requirements

Review the low-side switch from Lab 2. Compare Figures 1 and 5. Locate the gate on each device and the banded end of the diode. Read the motor precautions in P3 before applying power.

## Parts, Tools, and Supplies Required

- 1 × 2N7000 N-channel MOSFET and 1 × IRLZ44N N-channel power MOSFET
- 1 × red LED and 1 × 1N5818 Schottky diode
- 1 × 100 Ω resistor, 1 × 470 Ω resistor, and 1 × 10 kΩ resistor
- 1 × prewired 3–6 V brushed DC motor approved for 5 V operation
- 1 × motor holder or tape to secure the motor housing

<!-- page -->

## P1 · The 2N7000 as a Low-Side Switch

In Lab 2, a base current controlled the transistor switch. A MOSFET responds to the voltage between its **gate (G)** and **source (S)**. With S at 0 V, a voltage measurement at G gives **VGS**. The load connects between +5 V and the **drain (D)**.

![Front and perspective views of the onsemi 2N7000. With the flat face toward you and leads down, the order is source, gate, drain.](assets/2n7000.svg)

*Figure 1. 2N7000 lead order. Source — Original MECA-213 drawing based on the [onsemi data sheet](https://www.onsemi.com/download/data-sheet/pdf/2n7000-d.pdf).*

### 1.1 · LED circuit

Wear safety glasses. Turn off the **DC power supply output** before wiring. Leave the function generator disconnected. Set the DC power supply to **5.00 V** with a **200 mA** current limit. Use the negative terminal as **0 V** throughout this lab.

![DC power supply positive through 470 Ω and the red LED to drain D. Source S goes to 0 V. IN connects to G through 100 Ω, with a 10 kΩ pull-down from G to 0 V.](assets/led-switch.svg)

*Figure 2. Complete LED switch. IN is the free end of the 100 Ω resistor. Source — Original MECA-213 drawing.*

1. Hold the 2N7000 flat face toward you, leads down (**S, G, D**). Connect S to 0 V. Connect +5 V through **470 Ω** to the LED anode. Connect the LED cathode to D.
2. Connect **10 kΩ** from G to 0 V and **100 Ω** from G to **IN**. Leave IN disconnected. The 10 kΩ resistor pulls the gate toward 0 V when no signal is present.

### 1.2 · Gate voltage test

1. Set the digital multimeter to DC volts. Use the voltage and common inputs. Keep the black lead at 0 V and the red lead at G. Enable the DC power supply output. Read VGS and observe the LED.
2. Turn off the DC power supply output. Connect IN to +5 V. Enable the DC power supply output and repeat the observations. Turn off the DC power supply output. Disconnect the digital multimeter and **remove the link from IN to +5 V**.

✏️ **R2 · Gate control.** Report VGS and the LED state with IN disconnected and with IN at +5 V. Why would leaving the gate without a pull-down make the first test unreliable?

<!-- page -->

## P2 · Pulse-Width Modulation of an LED

Pulse-width modulation (PWM) changes the fraction of each period for which a signal is high. At a fixed frequency, a longer high pulse keeps the switch on for more of each cycle.

### 2.1 · Function generator setup

![Complete 2N7000 LED circuit with function generator HI at IN, LOW at 0 V, and oscilloscope CH1 at G.](assets/led-pwm.svg)

*Figure 3. The function generator drives the gate through 100 Ω. Source — Original MECA-213 drawing.*

1. With the **DC power supply output off** and the **function generator output off**, verify that IN is disconnected from +5 V. Connect function generator HI to IN and LOW to 0 V.
2. Set the function generator load to **High Z** first. Select **Pulse**, **1.00 kHz**, **25% duty cycle**, **0 V low**, and **+5 V high**. If needed, use **5 Vpp** with a **+2.5 V offset**.
3. Connect oscilloscope channel 1 (CH1) to **G** and its ground clip to **0 V**. Use a 10× probe with the matching channel setting, DC coupling, 2 V/div and 200 µs/div. Trigger on a rising CH1 edge near 2.5 V.
4. Enable the function generator output. Check that the gate swings from about 0 V to 5 V. If it does not, turn off the function generator output and check the settings before continuing. Enable the DC power supply output.

### 2.2 · Duty cycle and brightness

![A pulse train showing the high time from a rising to the next falling edge and the period from one rising edge to the next.](assets/pulse.svg)

*Figure 4. Read both intervals at the same voltage level. Source — Original MECA-213 illustration.*

Read the high time **tH** and period **T** from the oscilloscope grid. Change only the duty cycle to **75%**. Repeat the readings and compare LED brightness. If the function generator uses pulse width, use **250 µs** and **750 µs** at 1 kHz.

✏️ **R3 · PWM measurements.** For each setting, report tH, T, and **duty cycle (%) = 100 × tH / T**. Describe the change in brightness. Which signal properties stayed the same?

Turn off the **function generator output** and the **DC power supply output**. Keep the 75% setting for P3.

<!-- page -->

## P3 · Power MOSFET Motor Drive

A motor can draw much more current at startup than while spinning freely. Use the **IRLZ44N** for the motor. With its printed face toward you and leads down, the order is **G, D, S**. Check the marking before wiring.

> **Before wiring**, turn off the DC power supply output and the function generator output. Secure the motor housing with the shaft clear. Leave the shaft bare. Keep hair, hands, and wires away from it. Never hold or stall the shaft.

![Front view of the IRLZ44N, left to right gate, drain, source. The metal tab is drain. The band of the 1N5818 indicates the cathode and faces the positive motor terminal.](assets/motor-parts.svg)

*Figure 5. Power MOSFET and diode orientation. Source — Original MECA-213 drawing based on [Infineon](https://www.infineon.com/part/IRLZ44N) and [Vishay](https://www.vishay.com/docs/88525/1n5817.pdf) data sheets.*

### 3.1 · Motor and flyback diode connections

![Complete IRLZ44N motor drive. Motor and 1N5818 are in parallel between +5 V and D, with the cathode at +5 V. CH1 probes G, CH2 probes D. All instrument returns go to 0 V.](assets/motor-drive.svg)

*Figure 6. Complete motor circuit for P3 and P4. Both oscilloscope ground clips connect to 0 V. Source — Original MECA-213 drawing.*

1. Remove the LED, 470 Ω resistor, and 2N7000. Connect the IRLZ44N **source to 0 V**. Reconnect the 100 Ω resistor from IN to G and the 10 kΩ resistor from G to 0 V. Keep the metal tab clear of other conductors.
2. Connect the motor between **+5 V** and **D**. Connect the 1N5818 directly across the motor with short leads. Its **banded end goes to +5 V** and its unbanded end goes to **D**. Leave the diode installed for every motor test.
3. Connect oscilloscope CH1 to **G** and CH2 to **D**. Connect both ground clips and function generator LOW to **0 V**. A ground clip at D would bypass the MOSFET.

✏️ **R4 · Motor circuit.** Take one photo with both outputs off. Label G, D, S and the banded end of the diode. What path would current take if the diode were reversed and the MOSFET turned on?

<!-- page -->

### 3.2 · Motor startup and input power

Trace the motor circuit in Figure 6 before enabling either output. The motor and the diode share the same two nodes. The diode is reverse-biased when the MOSFET is on.

> **Stop conditions.** If the motor fails to start, stops turning under drive, or a component gets hot, turn off the DC power supply output and the function generator output immediately. Do the same if the DC power supply stays in constant-current mode (CC). Ask the instructor to check the circuit before restarting. Do not raise the current limit yourself.

1. Confirm **5.00 V** and a **200 mA** current limit on the DC power supply. Use a different limit only if the instructor has specified one for the motor at your station.
2. Check the function generator settings from P2. Enable the function generator output at **75%** duty cycle. Confirm the 0–5 V gate waveform on CH1, then enable the DC power supply output. Check that the motor starts.
3. Once the speed settles and the DC power supply is in constant-voltage mode (CV), read the **actual output current** on the DC power supply display **once**. Use the reading at 75% for R5. Leave the digital multimeter disconnected.

The DC power supply display estimates the average current drawn from the 5 V output. Estimate the input power from this output using **P_in (mW) = 5.00 × I_supply (mA)**. This value includes losses in the motor and MOSFET.

### 3.3 · Duty cycle and motor response

1. Observe the motor at **75%**. Reduce the duty cycle to **50%** and then **25%** while keeping the frequency and voltage levels fixed. Listen for a change in pitch and watch the shaft from a safe distance. If the change is unclear, say so.
2. If the motor stops at a lower setting, follow the stop procedure above. Mark that setting as stopped and skip any lower setting. Do not attempt to restart at low duty.
3. Turn off the DC power supply output and the function generator output. Leave the circuit intact for P4.

✏️ **R5 · Motor response and power.** Complete the table for the settings you tested. Include the single DC power supply current reading at 75% and estimate the electrical input power. Explain why the result cannot be used directly as the mechanical power at the shaft.

| Duty cycle | Pulse width at 1 kHz | Motor response relative to 75% |
| ---: | ---: | --- |
| 75% | 750 µs | Reference |
| 50% | 500 µs | |
| 25% | 250 µs | |

**Reading the display.** The set current limit is a ceiling. If the display shows amperes, multiply the measured value by 1,000 to obtain milliamps. If the reading fluctuates, use a representative value.

<!-- page -->

## P4 · Flyback Protection and Drain Voltage

When the MOSFET turns off, the current through the motor winding cannot change instantly. The drain voltage rises until the flyback diode conducts. For a short interval, the current circulates through the motor and diode in a closed loop.

### 4.1 · Current paths during one PWM cycle

![Full motor circuit with a high gate. Current flows from the positive DC power supply terminal through the motor and MOSFET to zero volts. The flyback diode is reverse-biased.](assets/path-on.svg)

*Figure 7. Gate high. The MOSFET conducts. Source — Original MECA-213 drawing.*

Trace the arrows in Figure 7. The drain is close to 0 V, so nearly the full DC power supply voltage appears across the motor. The banded end of the diode is at the higher potential.

![Full motor circuit just after turn-off. Current moves from D up through the flyback diode to the positive motor terminal and back through the motor to D.](assets/path-off.svg)

*Figure 8. Gate low, just after turn-off. The winding current continues in the same direction. Source — Original MECA-213 drawing.*

Follow the loop in Figure 8 starting at D. The drain can briefly sit **above +5 V** by about one diode forward drop. Once the winding current decays to zero, the diode stops conducting and the drain voltage can change again.

> **Keep the diode installed.** Use the two oscilloscope traces to study turn-off. Removing the diode can expose the MOSFET to a damaging voltage transient.

<!-- page -->

### 4.2 · Gate and drain waveforms

1. With the **DC power supply output off** and the **function generator output off**, confirm the probe connections in Figure 6. Set both oscilloscope channels to DC coupling, 10× with matching probes and 2 V/div. Start at **200 µs/div**.
2. Place the CH1 zero marker near the center of the screen and the CH2 zero marker near the bottom. Trigger on the **falling edge of CH1** at about **2.5 V**. Read each trace relative to its own zero marker.
3. Set the duty cycle to **75%**. Enable the function generator output, check CH1, then enable the DC power supply output. Reduce to **50%** if the motor ran reliably there. Otherwise stay at 75%. Follow the stop conditions in Section 3.2.
4. Find the falling edge of the gate pulse. Follow CH2 just before and just after that edge. If the transition is hard to see, try **20 µs/div**, keeping the falling edge near the center. You may also use oscilloscope cursors.

![Illustrative gate and drain waveforms on separate vertical scales. The gate falls, the drain rises from near zero, and the early off interval can show diode conduction above the positive rail.](assets/turn-off.svg)

*Figure 9. Example turn-off detail. The drain waveform varies with the motor. Source — Original MECA-213 illustration.*

**Reading CH2.** Start at the CH2 zero marker and count vertical divisions to the trace. Multiply by the CH2 volts per division. Look for a short, nearly flat segment after the edge. A single sharp peak can include ringing from the wiring.

✏️ **R6 · Switching evidence.** Include one oscilloscope image. Label G, D, and the falling gate edge. Estimate the drain voltage just before and just after turn-off from the grid. Can you resolve a level above the 5 V rail? If the trace is noisy or the interval is too short, describe what you can see.

✏️ **R7 · Flyback protection.** Starting at D, trace the current loop immediately after turn-off. Why can current still flow through the motor when the DC power supply is outside that loop? Explain what the diode protects and why the current reading in R5 cannot show the instantaneous winding current.

Turn off the **DC power supply output** and the **function generator output**. Wait for the shaft to stop before touching the circuit.

<!-- page -->

## Before You Leave

1. Verify that the DC power supply output and function generator output are off. Disconnect the motor and remove the oscilloscope probes.
2. Check that you have the R2–R5 readings and observations, the circuit photo, and the oscilloscope image. Complete R7 and the design recommendation in R8.
3. Return the 2N7000 and IRLZ44N to their separate bins. Return the motor with its leads intact for Lab 7. Clear the bench.

## Frequently Asked Questions

### The LED stays on with IN disconnected

Turn off the DC power supply output. Verify the 2N7000 lead order in Figure 1. A reversed drain and source can let current pass through the MOSFET’s internal diode. Check that the 10 kΩ resistor connects G to 0 V.

### The gate waveform is twice the expected amplitude

Turn off both outputs. Check that the function generator load is set to **High Z**. A 50 Ω load setting can give twice the displayed voltage into a high-impedance input. Check the 10× setting on the probe and the oscilloscope, then repeat the check in P2.

### The motor hums or the DC power supply stays in CC

Turn off the DC power supply output and function generator output immediately. Check the diode band, the IRLZ44N lead order, and the motor leads. Ask the instructor to check the startup current requirement. Never give the shaft a push while power is applied.

### The drain trace looks upside down

Check which channel is connected to the drain. When the gate is high, the MOSFET pulls the drain toward 0 V. The voltage across the motor is the voltage at its positive terminal **minus** the drain voltage. A low drain voltage can mean a large motor voltage.

### The trace has a narrow spike instead of a clear plateau

Check the falling-edge trigger. With both outputs off, shorten the CH2 ground connection to 0 V. Use the time scale in Section 4.2 to inspect the transition. A narrow spike alone does not establish the diode forward drop.

## References

- [onsemi · 2N7000 data sheet](https://www.onsemi.com/download/data-sheet/pdf/2n7000-d.pdf)
- [Infineon · IRLZ44N data sheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-irlz44n-datasheet-en.pdf)
- [Vishay · 1N5818 Schottky rectifier data sheet](https://www.vishay.com/docs/88525/1n5817.pdf)
- [Keysight · Function generator output load termination](https://helpfiles.keysight.com/BenchVueSoftware_HDML5HelpFiles/USBModular/FGApp/English/Content/Configure%20Waveforms/Output%20Load%20Termination.htm)
- [Texas Instruments · DC motor interfaces, Module 12, lecture 2](https://www.ti.com/en-us/design-development/educational-resources/video/6061779237001)

---

[← Lab 2](../Lab02/README.md) · [Table of Contents](../README.md) · [Lab 4 →](../Lab04/README.md)
