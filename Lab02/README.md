# Lab 2 — BJT Circuits and Switches

**MECA-213 · Electronics for Mechatronic Systems**  
Rochester Institute of Technology · Spring 2027

## Introduction

A technician opens a tool cabinet and a light comes on. After closing the door, the technician needs a few seconds of light to read a part number at the workbench. A door switch wired directly in series with the lamp turns the light off immediately.

In this lab, a red LED represents the lamp and a two-position switch represents the door. You will first let the switch carry the LED current. Then you will use a 2N3904 bipolar junction transistor (BJT) to control the LED with a smaller current. Finally, you will add a capacitor so the light stays on after the switch moves to OFF.

**Learning objectives**

- Identify the base, collector, and emitter of an NPN transistor.
- Calculate base and LED currents from voltage readings and known resistances.
- Use measured voltages to distinguish cutoff, forward-active operation, and saturation.
- Relate capacitance to the delay between a switch action and a change in LED current.

## Write-Up

> **✏️ Every item that begins with a pencil must appear in your lab report.** Submit one report per team. Use **R1–R8** as your checklist. Include units, label each photo, and use your own measurements.

✏️ **R1 · Title and introduction.** Include the lab title, names, section, and date. Describe the lighting requirement and explain why a direct switch alone cannot meet it.

**Results.** Follow R2–R7 in the procedure. Save the voltage readings, timing results, and a photo of the completed delay circuit before disassembly.

✏️ **R8 · Design recommendation.** The technician wants the lamp to reach the dimming threshold about five seconds after the door closes. Which of your two capacitors would you choose? Use your measurements to justify the choice and explain one reason another cabinet might give a different delay.

## Pre-lab Requirements

Review LED polarity and Ohm’s law. Locate the three transistor terminals in Figure 2. Predict what happens to the LED current if the base current increases while the LED resistor stays the same. Read the capacitor precautions in P4.

## Parts, Tools, and Supplies Required

- 1 × red LED
- 1 × three-terminal single-pole, double-throw (SPDT) switch
- 1 × 2N3904 NPN transistor
- 1 × 470 Ω resistor and 1 × 470 kΩ resistor
- 2 × 1 kΩ resistors and 2 × 10 kΩ resistors
- 1 × 470 µF electrolytic capacitor and 1 × 1000 µF electrolytic capacitor
- 1 × stopwatch or phone timer

<!-- page -->

## P1 · Direct Control of an LED

### 1.1 · Switch contacts and component identification

Put on safety glasses. Keep the **DC power supply output off** while building or changing any circuit. The negative DC power supply terminal is **0 V** throughout this lab. If the DC power supply enters constant-current mode (CC) or a component gets hot, turn off the DC power supply output and ask the instructor for help.

1. With the switch disconnected, plug the digital multimeter leads into **V/Ω** and **LO** (or **COM**). Select continuity mode. Find the pair of switch terminals that gives a continuous beep in one position. Move the switch and find the pair that now beeps.
2. The terminal shared by both pairs is the **common terminal (COM)** of the switch. Choose one position as **ON** and label the terminal it connects to COM. Label the other terminal **OFF**. Use these labels throughout the lab.
3. Check the loose resistors in resistance mode. Separate **470 Ω** from **470 kΩ**. The second resistance is 1,000 times larger. Switch the digital multimeter to **DC volts** and leave the current jacks empty.

![A 470 ohm resistor and a red LED connect the positive rail to switch COM. The ON contact goes to zero volts and the OFF contact is unused.](assets/led-switch.svg)

*Figure 1. Direct LED circuit with the switch in the ON position. Source — Original MECA-213 drawing. See [SparkFun’s switch guide](https://learn.sparkfun.com/tutorials/button-and-switch-basics).*

### 1.2 · LED voltage and current

1. Connect the positive terminal of the DC power supply through **470 Ω** to the LED anode at **A**. The longer lead of an untrimmed LED is usually the anode. The shorter lead next to the flat edge is the cathode.
2. Connect the LED cathode to switch COM. Connect the ON terminal to 0 V and leave the OFF terminal unconnected. Start with the switch at OFF.
3. With the **DC power supply output off**, set **5.00 V** and a **200 mA (0.200 A)** current limit. Keep the 470 Ω resistor in series with the LED. It sets the LED current during normal operation.
4. Enable the DC power supply output and move the switch to ON. Keep the black digital multimeter lead at 0 V and touch the red lead to A. Read **VA**, then move the switch to OFF.

✏️ **R2 · Direct switch.** Record the LED state in each position and VA with the switch ON. Calculate the ON current using **I_LED = (5.00 V − VA) / 470 Ω**. This gives amperes. Multiply by 1,000 for milliamps. Explain why the LED needs the 470 Ω resistor even with the DC power supply current limit set.

Turn off the **DC power supply output**. Keep the 470 Ω resistor and LED connected to each other for P2.

<!-- page -->

## P2 · The 2N3904 as a Low-Side Switch

In a low-side switch, the transistor completes the path from the load to 0 V. The switch now controls current into the **base (B)**. LED current flows through the **collector (C)** and leaves through the **emitter (E)**.

![Flat face of the Diotec 2N3904 facing the reader, with leads pointing down in emitter, base, collector order. The capacitor minus stripe marks the negative lead.](assets/polarities.svg)

*Figure 2. Component orientation. Source — Original MECA-213 drawing based on the [Diotec 2N3904 data sheet](https://diotec.com/request/datasheet/2n3904.pdf) and [Panasonic capacitor guidance](https://eu.industrial.panasonic.com/sites/default/pidseu/files/downloads/files/id_almiec_e.pdf).*

### 2.1 · Transistor connections

With the **DC power supply output off**, disconnect all three switch terminals from the P1 circuit, including the old wire from ON to 0 V. Leave the positive DC power supply terminal connected to the 470 Ω resistor.

1. Hold the illustrated 2N3904 with the flat side facing you and the leads pointing down. From left to right the leads are **E, B, C**. Check with the instructor if your part differs. Insert the leads into three separate breadboard contact groups.
2. Connect the LED cathode to **C** and connect **E** to 0 V. The LED anode is still point **A**.
3. Connect switch **ON** to +5 V through **1 kΩ**. Connect switch **OFF** to 0 V through **10 kΩ**. These two resistors remain in place for the rest of the lab.
4. Label switch COM as **S**. Connect **S to B** through the second **10 kΩ** resistor. This is the base resistor **RB**. You will change only RB in P3.

![ON connects through 1 kilohm to 5 volts. OFF connects through 10 kilohms to zero volts. S drives the base through RB. The LED cathode connects to the collector and the emitter connects to zero volts.](assets/bjt-switch.svg)

*Figure 3. Transistor switch with RB = 10 kΩ. Source — Original MECA-213 drawing.*

**Check before power-up.** Follow the path from +5 V through the 470 Ω resistor, LED, collector, and emitter to 0 V. Check that neither switch contact is wired directly to a DC power supply terminal. Leave the capacitor out until P4.

<!-- page -->

### 2.2 · Breadboard layout and operating check

Use Figure 4 as a wiring guide. In each numbered column, **a–e** form one group and **f–j** another. If your switch pins do not fit, use three separate jumpers to the indicated groups. Never force the pins.

![Breadboard viewed from above with the transistor flat face toward the upper positive rail. The switch COM is b11. The purple extension and the capacitor at the right are added only in P4.](assets/breadboard.svg)

*Figure 4. Source — Original MECA-213 layout. Leave out the purple jumper, capacitor, and far-right blue jumper until P4.*

| Connection | Example holes or terminals |
| --- | --- |
| +5 V rail | Jumpers to j3 and b5 |
| LED branch | 470 Ω from g3 to g8. LED anode at j8 and cathode at j10 |
| 2N3904 | C at h10, B at h11, E at h12. Flat face toward the + rail |
| Switch | ON at b10, COM at b11, OFF at b12. Verify with continuity first |
| Switch resistors | 1 kΩ from a5 to a10. 10 kΩ from a12 to a18 |
| RB | 10 kΩ from c11 to g11 across the center gap |
| 0 V return | Jumper from f12 to d18 and another from b18 to the 0 V rail |

1. Set the switch to OFF. Confirm that the + and − rails go to +5 V and 0 V. Enable the **DC power supply output**. Keep the black digital multimeter lead at 0 V. With the red lead at B, read **VB**. Observe the LED.
2. Move the switch to ON. Measure **VB**, **VC**, and **VA** relative to 0 V by touching the red lead to B, C, and A in turn. Use free holes in the same contact groups, such as f11, f10, and i8. Because the emitter is at 0 V, **VC = VCE**.
3. Move the switch to OFF and turn off the **DC power supply output**. Check that the LED goes dark.

✏️ **R3 · Switching behavior.** Record the LED state and VB in both positions. Enter the three ON voltages in the 10 kΩ row of R4. Which position puts the transistor in cutoff? What does the measured ON value of VCE tell you about the voltage lost in the switch?

<!-- page -->

## P3 · Base Current and Saturation

A transistor can be conducting without being fully on. In the **forward-active region**, more base current generally produces more collector current. In **saturation**, the collector voltage is low and the external LED circuit limits how much additional current can flow.

### 3.1 · Base resistance test

1. Start with the switch OFF and the **DC power supply output off**. Locate RB between S and B. Replace it with **470 kΩ**. Keep the 470 Ω LED resistor and both switch resistors unchanged.
2. Enable the DC power supply output, move the switch to ON, and measure **VB, VC, and VA** as in P2. Observe the LED brightness.
3. Move the switch to OFF and turn off the DC power supply output. Replace RB with the spare **1 kΩ** resistor. Repeat the ON measurements.
4. Move the switch to OFF and turn off the DC power supply output. **Restore RB to 10 kΩ** for the delay circuit.

### 3.2 · Current calculations

![In the ON position, the 1 kilohm resistor and RB are in series from 5 volts to the base. The 470 ohm resistor runs from 5 volts to the LED anode A.](assets/current-paths.svg)

*Figure 5. The two current paths with the switch ON and no capacitor. Source — Original MECA-213 drawing.*

The ON contact places the 1 kΩ resistor in series with RB. The OFF contact is open, so its 10 kΩ resistor carries no current. The voltage across the LED resistor is **5.00 V − VA**.

- **Base current in mA** = (5.00 − VB) / (1.00 + RB), with VB in volts and RB in kΩ.
- **LED current in mA** = (5.00 − VA) / 0.470, with VA in volts.

✏️ **R4 · Base drive.** Complete the table using your P2 and P3 readings. Show one sample calculation for each current. Use at least three decimal places for base current in mA so that a small current remains visible.

| RB (kΩ) | VB (V) | VC (V) | VA (V) | Base current (mA) | LED current (mA) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 470 | | | | | |
| 10 | | | | | |
| 1 | | | | | |

✏️ **R5 · Evidence of saturation.** Use VB and VC to classify each ON case as forward-active or saturated. From 10 kΩ to 1 kΩ, did the LED current increase in proportion to the base current? Use your data to select RB for a bright LED with low base current.

**Interpretation tip.** When the NPN transistor conducts, VC below VB indicates saturation. VC above VB indicates forward-active operation. If the readings are too close to distinguish, say so.

<!-- page -->

## P4 · Capacitor-Controlled Turn-Off Delay

With the switch ON, the capacitor charges through the 1 kΩ resistor. In the OFF position, the capacitor has two discharge paths. Trace one through the 10 kΩ resistor on the OFF terminal and the other through RB and the base–emitter junction. Follow the LED branch separately.

### 4.1 · Capacitor installation

> **Check the polarity before enabling the DC power supply output.** Use a capacitor marked above 5 V. The stripe marked with minus signs goes to 0 V. Never reverse an electrolytic capacitor or short its leads to discharge it. If a component gets hot or the DC power supply displays CC, turn off the DC power supply output and ask the instructor for help.

![P2 circuit with a polarized capacitor from S to zero volts. The positive lead connects to switch COM at S and the negative stripe faces the zero volt return.](assets/delay-circuit.svg)

*Figure 6. Add one capacitor between S and 0 V. Source — Original MECA-213 drawing.*

1. Turn off the **DC power supply output**. Set the switch to OFF. Verify that RB is **10 kΩ** and that the two switch resistors are still in place.
2. Install the **470 µF** capacitor. Connect its positive lead to **S** and its negative lead to **0 V**. In Figure 4, the purple jumper connects a11 to c20. The capacitor goes from d20 (+) to d22 (−), with b22 connected to the 0 V rail.
3. Set the digital multimeter to **DC volts**. Put the black lead at 0 V and the red lead at **A**, the junction of the 470 Ω resistor and the LED anode. Keep the leads there during each timing run.
4. Enable the DC power supply output at **5.00 V**. Move the switch to ON. Check that the LED lights and VA settles below 3.50 V. Move the switch to OFF and watch how VA changes as the LED fades.

✏️ **R6 · Delay circuit.** Include a clear photo of your circuit. Mark S, A, the two capacitor terminals (+ and −), and RB. Describe what you observed after switching to OFF. Which component continues to supply base current, and where does the LED current come from?

<!-- page -->

### 4.2 · Delay measurements

The LED can remain faintly visible for a long time. Use the same electrical threshold in every run. As LED current falls, the voltage drop across the 470 Ω resistor decreases, so **VA rises** toward 5 V. For this lab, the dimming threshold is **VA = 3.50 V**. The LED may still glow at that point.

![An illustrative voltage trace marks the delay from the switch moving to OFF until the rising LED anode voltage first reaches 3.50 volts.](assets/timing.svg)

*Figure 7. Stopwatch start and stop points. Source — Original MECA-213 illustration. The horizontal axis is schematic.*

1. With the **DC power supply output enabled** and the 470 µF capacitor installed, move the switch to ON. Let the capacitor charge for **at least 5 seconds**. Use the same charging interval in every run.
2. Start the stopwatch as you move the switch to **OFF**. **Leave the DC power supply output enabled.** Stop the stopwatch when the digital multimeter first reads **3.50 V or higher** at A. Repeat steps 1 and 2 for a second trial.
3. Leave the switch at OFF. Turn off the **DC power supply output**. Move the red digital multimeter lead to **S** and keep the black lead at 0 V. Wait until the capacitor voltage is **below 0.10 V**. If it does not fall, check the OFF connection with the instructor.
4. Replace the 470 µF capacitor with the **1000 µF** capacitor using the same polarity. Return the red digital multimeter lead to A. Enable the DC power supply output and repeat both trials.
5. Repeat the discharge check in step 3. Keep the 1000 µF capacitor installed if you plan to try the optional check below.

✏️ **R7 · Effect of capacitance.** Complete the table. Divide the 1000 µF mean delay by the 470 µF mean delay and compare the result with **1000 / 470**. Explain the trend and identify one source of uncertainty in the timing method.

| Capacitance | Trial 1 (s) | Trial 2 (s) | Mean delay (s) |
| --- | ---: | ---: | ---: |
| 470 µF | | | |
| 1000 µF | | | |

**Optional oscilloscope check.** With the 1000 µF capacitor still installed and the DC power supply output off, connect both oscilloscope ground clips to 0 V. Put CH1 at S and CH2 at A. Use DC coupling, matched 10× probe settings, 1 V/div with zero near the bottom, and 2 s/div. Enable the DC power supply output and repeat a run. On the grid, compare the falling voltage at S with the rising voltage at A. Repeat step 3 before disassembly.

<!-- page -->

## Before You Leave

1. Leave the switch at OFF and the **DC power supply output off**. Confirm that the capacitor voltage is below 0.10 V before handling it. Disconnect the DC power supply.
2. Check that you have the readings for all three base resistors, the circuit photo, and two delay measurements for each capacitor.
3. Return the 470 Ω and 470 kΩ resistors to their correct drawers. Keep the 2N3904 separate from the similar-looking 2N3906. Return all components and clear the bench.

## Frequently Asked Questions

### The LED stays dark in P1

Turn off the DC power supply output. Check the LED orientation and verify that its leads occupy separate breadboard groups. Confirm that the series resistor is **470 Ω**. A 470 kΩ resistor in the same position can make the LED appear dark.

### The switch operates in the opposite direction

The position of the lever does not always identify the connected terminal. Turn off the DC power supply output, disconnect the switch, and repeat the continuity check in P1. Use the pair that actually connects in each position.

### The LED worked in P1 but stays dark in P2

Check VB with the switch ON. If it is near zero, trace the path through the 1 kΩ resistor, switch COM, and RB. Turn off the DC power supply output before correcting any wiring. Verify the transistor orientation and confirm that all three leads occupy separate groups.

### Two base resistors give almost the same brightness

Compare the measured collector voltages and calculated LED currents. Once the transistor is saturated, changing RB can have a much larger effect on the base current than on the LED current.

### The LED turns off immediately in P4

Check that the capacitor’s positive lead goes to **S**, before RB. If you place it at B, the base–emitter junction limits the charging voltage. Check that the OFF contact returns to 0 V through 10 kΩ and that you left the DC power supply output enabled during timing.

### VA never reaches 3.50 V

Confirm that the red digital multimeter lead is at **A**. The voltage at S falls after switching OFF, while the voltage at A rises. If VA stays low, check for a permanent connection between S and +5 V. Follow the discharge procedure before changing the circuit.

## References

- [UW GIX · TECHIN 512, Lab 3, BJT Timer Circuit](https://github.com/GIXLabs/SAndC/tree/main/Lab3) — Inspiration for the LED, transistor switch, and timer sequence.
- [Diotec Semiconductor · 2N3904 data sheet](https://diotec.com/request/datasheet/2n3904.pdf)
- [SparkFun · Transistor operating modes](https://learn.sparkfun.com/tutorials/transistors/)

---

[← Lab 1](../Lab01/README.md) · [Table of Contents](../README.md) · [Lab 3 →](../Lab03/README.md)
