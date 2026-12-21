# Lab 1 — Diode Circuits, Rectification & Zener Regulation

**MECA-213 · Electronics for Mechatronic Systems**  
Rochester Institute of Technology · Spring 2027 · Teams of two · 110 minutes

## Introduction

Can you use both halves of a sine wave to drive current through a load in just one direction? You will answer these questions by moving from one diode to a four-diode bridge. Then you will see how a reverse-biased Zener diode can limit the voltage across that same load.

**Learning objectives**

- Identify a diode’s cathode and infer current from the voltage across a known resistor.
- Trace the conducting path in each half-cycle and relate it to the height and spacing of the output pulses.
- Measure a voltage between two ungrounded nodes with two oscilloscope channels.
- Use measurements to distinguish voltage regulation from ordinary voltage division.

## Write-Up

> **✏️ Every item beginning with a pencil is required in your lab report.** Submit one report per team. Use **R1–R8** as a checklist. Report your own measurements with units and identify the traces in each figure caption.

✏️ **R1 · Title and introduction.** Give the lab title, both names, section, and date. In two or three sentences, state what you set out to find about rectification and voltage regulation.

Collect the readings and images for **R2–R7** before dismantling each circuit. You can finish the calculations and explanations after class.

✏️ **R8 · Discussion and conclusion.** Use one measured comparison to explain what the bridge gains and what it costs. Then use one Zener measurement to explain the limits of voltage protection. Discuss one difference between a prediction and your data and give a plausible cause.

## Pre-lab Requirements

Read the syllabus safety manual. Locate the cathode band in Figure 2. Review Ohm’s law and the difference between peak and peak-to-peak voltage. Before coming to class, predict the positive peak and period of an 8 V peak-to-peak sine wave at 200 Hz with zero offset. Bring a way to save two scope images.

| Time from start | Bench activity | Minutes |
| --- | --- | ---: |
| 0–10 | Identify the instruments and check the parts | 10 |
| 10–30 | Part 1 · Forward and reverse bias | 20 |
| 30–50 | Part 2 · Half-wave rectification | 20 |
| 50–85 | Part 3 · Full-wave bridge rectification | 35 |
| 85–105 | Part 4 · Zener regulation and protection | 20 |
| 105–110 | Check your data and clear the bench | 5 |

<!-- page -->

## Parts, Tools, and Supplies Required

![Electronics bench with a stacked DC supply at left, oscilloscope at center, and solderless breadboard below.](assets/bench.jpg)

*Figure 1. MECA-213 laboratory station. Source — Bench photograph provided by Haonan Peng.*

Find the DC supply at the bottom of the left stack and the oscilloscope with probe leads near the center. Identify the function generator by its waveform controls and **OUTPUT** connector. Find the digital multimeter (DMM) by its **V/Ω** and **LO** input jacks. Check the labels at your own station.

| Per team | What to collect |
| --- | --- |
| Instruments | Adjustable DC supply, function generator, two-channel oscilloscope, DMM |
| Leads | Two matched 10× probes with ground clips, BNC-to-clip generator cable, supply leads, DMM leads |
| Components | Four 1N4004 diodes, one 5.1 V BZX55C5V1 Zener diode, one 10 kΩ load resistor (¼ W or higher), one 100 Ω series resistor (½ W) |
| Work area | Solderless breadboard, jumpers, safety glasses for both partners |

### Before you connect power · 10 min

1. Put on safety glasses. Keep both source outputs **off**. Use only one source at a time. Disconnect it before switching sources or changing the wiring.
2. Plug the DMM leads into **V/Ω** and **LO** (or **COM**). Measure each loose resistor in resistance mode and save both readings for R2 and R6. Keep the 100 Ω and 10 kΩ parts separate. Switch to **DC volts** afterward. Leave the current jacks empty throughout this lab.
3. Keep the Zener separate from the four rectifiers. If the part number differs or is unclear, check with your instructor before Part 4. One partner wires the circuit while the other checks each connection. Swap roles after Part 2.

> **Stop if a component gets hot, a supply enters constant-current mode (CC), or you are unsure about grounding.** Turn off the output and ask the instructor or TA to check the circuit. Never defeat the oscilloscope’s protective earth connection.

<!-- page -->

## Part 1 · Which way does the diode conduct?

**20 min · DC supply and DMM**

The stripe on a 1N4004 marks the **cathode (K)**. The other end is the **anode (A)**. In Figure 2 the colored bar in the symbol and the band on the part identify the same end. A forward-biased diode can conduct appreciable current when its anode is more positive than its cathode.

![Forward circuit with the band toward the resistor and reverse circuit with the band toward the positive supply. Both use a 10 kΩ resistor.](assets/diode-bias.svg)

*Figure 2. Flip only the diode. Source — Original MECA-213 drawing. Band convention from the [Good-Ark 1N4004 data sheet](https://goodarksemi.com/docs/datasheets/general_purpose_rectifiers/1N400x.pdf).*

### 1.1 · Measure the forward current without an ammeter

1. Start with the **left circuit**. Wire supply positive to the unbanded end of one 1N4004. Connect its banded end to one end of the 10 kΩ resistor. Connect the other resistor lead to supply negative.
2. With the output off, set one supply channel to **0.40 V** with a **20 mA current limit**. Ask for help if you cannot confirm the limit. Have your partner trace the complete path back to the supply.
3. Turn the output on. Measure the actual supply voltage **Vs** across the circuit. Leave the black DMM lead at supply negative. Move the red lead to the diode–resistor junction to measure **VR** across the resistor.
4. Repeat at **1.00 V** and **5.00 V**. Note what happens to the diode voltage as current increases.

### 1.2 · Reverse the diode

Turn the output off. Flip just the diode as shown on the right. Keep the DMM polarity unchanged. Repeat the measurements at **5.00 V**, then turn the output off and disconnect the supply.

✏️ **R2 · Diode measurements.** Include your measured load resistance and a completed table. Define VAK as anode voltage minus cathode voltage. Find current magnitude from **I = VR / R** with the shown polarity. Use **VAK = Vs − VR** for the forward rows and **VAK = VR − Vs** for the reversed row. Explain the difference between the two 5 V readings. If VR reads zero, report the meter resolution. Can you rule out a smaller leakage current?

| Orientation | Set Vs (V) | Measured Vs (V) | VR (V) | VAK (V) | I (µA) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Forward | 0.40 | | | | |
| Forward | 1.00 | | | | |
| Forward | 5.00 | | | | |
| Reverse | 5.00 | | | | |

**Unit check.** A voltage in volts divided by a resistance in kilohms gives current in milliamps. Multiply by 1,000 to express it in microamps.

<!-- page -->

## Part 2 · What happens to the negative half-cycle?

**20 min · Function generator and oscilloscope**

Restore the forward orientation from Part 1. The generator now drives the circuit. **X** is the input, **Y** is the output, and **G** is the shared reference. The output is the voltage across the same 10 kΩ load. We will add filtering in Lab 6. For now, leave the pulses visible.

![Generator HI and CH1 tip at X, diode band and CH2 tip at Y, load from Y to G, generator LOW and both ground clips at G.](assets/half-wave.svg)

*Figure 3. Half-wave rectifier and probe connections. Source — Original MECA-213 drawing.*

### 2.1 · Set up and verify the input

1. Check that the DC supply leads are disconnected. With the generator output off, connect **HI to X** and **LOW to G**. Use the main waveform output, not the sync connector.
2. Attach **both probe ground clips to G**. Put the CH1 tip at X and the CH2 tip at Y. Make sure the diode band faces Y. Match each probe’s 10× switch to its channel’s 10× setting.
3. Apply the settings below. If only a 50 Ω setting is available, start at **4 Vpp** and verify the waveform on CH1.

| Control | Starting setting |
| --- | --- |
| Generator | Sine, 200 Hz, 0 V offset, High-Z load setting, 8.0 Vpp |
| CH1 and CH2 | DC coupling, high-impedance inputs, 1 V/div, zero markers aligned |
| Time and trigger | 1 ms/div, rising edge on CH1, trigger level near 0 V |

**Verify the amplitude.** Enable the generator. Check that CH1 swings from about **−4 V to +4 V**. If it does not, check the load and probe settings first. Record the actual positive input peak for your comparison.

### 2.2 · Measure the output

Find the CH2 zero marker. With voltage cursors, measure from zero to the positive crest. With time cursors, measure from one output crest to the next. Use the same two measurements again in Part 3. A scope’s peak-to-peak readout alone does not tell you where zero is.

✏️ **R3 · Half-wave capture.** Include one screenshot or clear photograph showing both traces over at least two input cycles. Label CH1 and CH2, voltage and time scales, input and output positive peaks, and output pulse spacing. During which half-cycle does the diode conduct? Use the traces to support your answer.

**Before moving on**, verify that the image is readable. Turn off the generator output. Leave the frequency, offset, and amplitude settings unchanged.

<!-- page -->

## Part 3 · Can both half-cycles drive the load?

**35 min total · Allow 20 min for wiring and 15 min for measurements**

### 3.1 · Build a four-diode bridge

With the generator off and its leads disconnected, remove the half-wave circuit. Keep the 10 kΩ load and add three more 1N4004s. The generator connects across **X and G**. The resistor connects across a different pair of nodes, **P and N**.

![Bridge schematic with four 1N4004 diodes. P joins the cathodes of D1 and D2. N joins the anodes of D3 and D4. The load connects P to N.](assets/bridge.svg)

*Figure 4. P and N are the two ends of the load. Source — Original MECA-213 drawing. See the [Analog Devices bridge overview](https://www.analog.com/en/resources/glossary/full-bridge-rectifier.html).*

![Top-down breadboard layout. P and X are on the left and right of row 10, respectively. G and N are on the left and right of row 16.](assets/bridge-breadboard.svg)

*Figure 5. One possible layout viewed from above. Source — Original MECA-213 drawing. The light stripe on each black body marks the cathode.*

Use a section where holes **a–e** in one row are connected and **f–j** form a separate group across the center gap. Use node names if your labels differ. Keep bare leads from touching. The resistor’s color bands may differ from the drawing.

| Device | Anode · no band | Cathode · band |
| --- | --- | --- |
| D1 | X · h10 | P · c10 |
| D2 | G · b16 | P · b10 |
| D3 | N · i16 | X · i10 |
| D4 | N · h16 | G · c16 |

Connect the **10 kΩ resistor from e10 (P) to f16 (N)**. Check that two bands meet at P and two unbanded leads meet at N. Leave the output off until you complete the grounding check below.

<!-- page -->

### 3.2 · Measure across the bridge without shorting it

> **Both scope ground clips go to G. Never attach a ground clip to P or N.** The two probe grounds share an electrical connection. Grounding N while G is grounded would join two different bridge nodes and could short the source through a diode during part of the cycle.

1. Connect generator **HI to X (j10)** and **LOW to G (a16)**. Clip onto separate short jumpers. Place both ground clips at **G** using **d16 and e16**.
2. To check the input, put the CH1 tip on X (g10). Briefly enable the output and save the measured input peak for R5. Check the period. Check for a clean 200 Hz sine wave near 8 Vpp. **Turn the output off** before moving the tips.
3. Move the **CH1 tip to P (a10)**. Put the **CH2 tip at N (j16)**. Check the two ground clips again. Use the same probe attenuation, DC coupling, and vertical scale on both channels.
4. Turn on the output. Select **Math → Subtract → CH1 − CH2**. This gives the voltage across the load because **(VP − VG) − (VN − VG) = VP − VN**. Trigger on a rising CH1 edge near +1 V if the display drifts.
5. Find the **Math trace’s own zero marker**. Adjust its scale and position so you can see the entire trace. Use cursors on Math to measure the positive peak and the time between adjacent crests. If automatic measurements cannot select Math, use the grid and its displayed scales.

✏️ **R4 · Bridge capture.** Include one readable scope image showing CH1, CH2, and Math. Identify the subtraction order, zero reference, and scales. Mark the Math peak and crest spacing. Explain why CH1 alone does not give the load voltage.

### 3.3 · Compare the two rectifiers

✏️ **R5 · Current paths and waveform comparison.** Trace a complete path through the bridge for **X above G** and a second path for **X below G**. Name the two conducting diodes in each path and show the current direction through the resistor. Use your data to complete the table. Calculate the pulse frequency as **1,000 / spacing in ms**. Divide each peak loss by the number of conducting diodes in that path. Compare both results with your 5 V forward drop from Part 1.

| Quantity | Half-wave | Bridge |
| --- | ---: | ---: |
| Measured positive input peak (V) | | |
| Measured positive load peak (V) | | |
| Input peak minus load peak (V) | | |
| Time between load crests (ms) | | |
| Load pulse frequency (Hz) | | |

**Disconnect the AC setup.** Disable the generator. Remove its cable and both probes from the board before connecting the supply in Part 4.

<!-- page -->

## Part 4 · How well does a Zener limit voltage?

**20 min · DC supply and DMM**

A sensor input may need protection from an excessive voltage. You will model the input with a 10 kΩ resistor and compare the load voltage with and without a Zener. No microcontroller is connected in this experiment.

![Supply positive feeds a 100 Ω resistor. The 5.1 V Zener cathode and 10 kΩ load share the output. The Zener anode and the other load lead return to supply negative.](assets/zener.svg)

*Figure 6. Shunt regulator. Source — Original MECA-213 drawing. Device ratings from the [Vishay BZX55 data sheet](https://www.vishay.com/docs/85604/bzx55.pdf).*

### 4.1 · First measure the unprotected load

1. Remove the bridge. Build Figure 6 **without the Zener**. Use the **100 Ω, ½ W** resistor in series with the supply and the **10 kΩ** load from Vout to return. Check that you have not swapped them.
2. Set the supply to **6.50 V**, limit **20 mA**. In DC volts, measure the actual input and the voltage across the load. Turn off the output.

### 4.2 · Add the Zener in reverse bias

1. Connect the Zener **band to Vout** and its unbanded end to supply negative. Keep the 100 Ω resistor in place. **Never connect the Zener directly across the supply.**
2. With the output off, set **4.00 V**. Turn it on. Measure Vs and Vout. Repeat at **5.60 V** and **6.50 V**. Stop at 6.50 V. If the supply shows CC, disable it and check the wiring with the instructor.
3. Turn off the supply. This Zener is rated at 5.1 V at **5 mA**. Voltage varies with current and device.

✏️ **R6 · Regulation data.** Include both measured resistor values and the table. For the last two rows, calculate **Is = (Vs − Vout) / Rs**, **IL = Vout / RL**, and **IZ = Is − IL** using your measured values. Use volts and ohms to obtain amperes, then convert to mA.

| Zener | Set Vs (V) | Measured Vs (V) | Vout (V) | Is (mA) | IL (mA) | IZ (mA) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Absent | 6.50 | | | — | — | — |
| Installed | 4.00 | | | — | — | — |
| Installed | 5.60 | | | | | |
| Installed | 6.50 | | | | | |

✏️ **R7 · Protection check.** At 6.50 V, how much did adding the Zener reduce Vout? Compare the changes in Vs and Vout between the last two rows. Explain the role of Rs. Would you rely on this circuit alone to keep a device below a strict 5.00 V maximum? Use your data and the specified **4.8–5.4 V at 5 mA** range.

<!-- page -->

## Before You Leave · 5 min

1. Switch off both outputs and disconnect the supply and generator. Check that both partners have access to the two scope images, resistor values, and readings for R2–R7. Verify that the scales and zero markers are legible.
2. Disassemble the circuit. Return the Zener and the 1N4004s to their correct bins. Give unidentified parts to the instructor or TA.
3. Return the DMM to DC voltage mode. Coil the leads, return the probes, and clear the work surface.

## Frequently Asked Questions

### Why does the generator say 8 Vpp while the scope shows nearly 16 Vpp?

A generator configured for a 50 Ω load may deliver nearly twice the displayed amplitude into a high-impedance circuit. Disable its output, select High-Z if available, and verify the waveform on CH1. If the discrepancy is tenfold, check the probe switch and channel attenuation.

### Why is the half-wave output almost zero?

Check the input on CH1 first. If it looks right, follow the path from X through the diode to Y and through the resistor to G. Check that the two diode leads are in different connected groups. If only the negative half appears, inspect the band direction.

### Why do I still see only one pulse per input period on the bridge?

Make sure you are reading **Math**, not one channel. With power off, check all four bands against Figure 5. A missing conduction path can remove alternate pulses. Verify that G and N have not been joined by a ground clip or a jumper.

### Why is the Math trace upside down or unstable?

Check the tip positions and subtraction order. CH1 goes to P and CH2 to N. Match the probe factors. Trigger from CH1 near +1 V and ensure that channel inversion is off. Do not move a ground clip to change the sign.

### Why is my Zener output near a normal forward diode drop?

Turn off the output. Check the band and confirm that the component is a Zener. A forward-connected Zener behaves like an ordinary forward-biased diode. If the output instead follows the supply at every setting, check whether the Zener actually spans the load.

## Instrument References

- [Keysight · Output load termination](https://helpfiles.keysight.com/Standalone_BenchVueSoftware_PW_HelpFiles/PWFGApp/Content/Configure%20Waveforms/Waveform%20Configuration/Output%20Load%20Termination.htm)
- [Tektronix · Differential measurement with two passive probes](https://www.tek.com/en/support/faqs/how-can-i-make-differential-measurement-passive-probes)
- [Tektronix · Oscilloscope grounding and operator protection](https://www.tek.com/en/documents/technical-brief/floating-oscilloscope-measurements-and-operator-protection)

---

[← Lab 0](../Lab00/README.md) · [Table of Contents](../README.md) · [Lab 2 →](../Lab02/README.md)
