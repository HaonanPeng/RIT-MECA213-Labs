# Lab 1 — Diode Circuits, Rectification & Zener Regulation

**MECA-213 · Electronics for Mechatronic Systems**  
Rochester Institute of Technology · Spring 2027

## Introduction

A small wind turbine powers a remote weather station. The generator produces an alternating voltage that rises and falls with wind speed. The station’s sensor electronics need a steady DC voltage. What happens to the station when a gust increases the generator voltage, or when the wind dies down?

In this lab, you will investigate two stages of a power circuit. First, you will use diodes to steer current through a load in one direction. Then, in a separate DC circuit, you will test how a Zener diode responds to a rise in input voltage. A 10 kΩ resistor represents the sensor electronics. In Lab 6, you will investigate how to smooth the pulses left by rectification.

**Learning objectives**

- Relate diode orientation to the current through a load.
- Compare the number and height of the pulses produced by two rectifier circuits.
- Use voltage readings to explain when a Zener diode can protect a load and where its protection falls short.

## Write-Up

> **✏️ Every item that begins with a pencil must appear in your lab report.** Submit one report per team. Use **R1–R8** as your checklist. Include units with measurements and identify the traces on each oscilloscope image.

✏️ **R1 · Title and introduction.** Include the lab title, names, section, and date. In your own words, describe the two problems the weather station faces when it draws power from the generator.

**Results.** Follow R2–R7 in the procedure. Save your readings and the two oscilloscope images before you take the circuits apart.

✏️ **R8 · Conclusion.** Return to the weather station. If you connected a sensor directly to the unfiltered bridge, would it receive a steady voltage? Cite one observation from the lab and identify one problem that still needs to be solved.

## Pre-lab Requirements

Read the lab safety section of the syllabus. Review Ohm’s law and locate the cathode band in Figure 1. Sketch one cycle of a 200 Hz sine wave with an 8 V peak-to-peak amplitude and zero DC offset. Mark the positive peak and the duration of one cycle.

## Parts, Tools, and Supplies Required

Collect the following components from the parts drawers.

- 4 × 1N4004 rectifier diodes
- 1 × 1N5240B Zener diode
- 1 × 10 kΩ resistor
- 1 × 100 Ω resistor

Keep the 1N5240B separate from the 1N4004 diodes. Ask the instructor about any unclear markings.

<!-- page -->

## P1 · Forward and Reverse Bias of a Diode

The 1N4004 band and the symbol’s bar mark the **cathode (K)**. The opposite end is the **anode (A)**.

![Two series circuits with a 10 kΩ resistor. In forward bias the band faces the resistor. In reverse bias it faces the positive terminal of the DC power supply.](assets/diode-bias.svg)

*Figure 1. Diode orientation. Source — Original MECA-213 drawing based on the [Good-Ark 1N4004 data sheet](https://goodarksemi.com/docs/datasheets/general_purpose_rectifiers/1N400x.pdf).*

> **Safety.** Keep the DC power supply and function generator outputs off while wiring. If a component gets hot or the DC power supply enters constant-current mode (CC), turn off both outputs and ask for help.

### 1.1 · Forward bias

1. Put on safety glasses. Disconnect the function generator.
2. Use the **V/Ω** and **LO** (or **COM**) jacks on the digital multimeter. Check the two loose resistors in resistance mode, then select **DC volts**. Keep the current jacks empty throughout the lab.
3. Connect the positive terminal of the DC power supply to the unbanded end of a 1N4004. Connect the 10 kΩ resistor from the banded end to the negative terminal of the DC power supply.
4. Keep the digital multimeter across the resistor for P1. Place the red lead at the diode–resistor junction and the black lead at the negative DC power supply terminal.
5. With the **DC power supply output off**, set **0.40 V** and a **200 mA (0.200 A)** current limit. Enable the DC power supply output. Read VR at **0.40 V**, **1.00 V**, and **5.00 V**.

### 1.2 · Reverse bias

Turn **off the DC power supply output**. Reverse only the diode. Enable the DC power supply output at **5.00 V** and read VR again. Turn off the DC power supply output and disconnect its leads.

✏️ **R2 · Diode measurements.** Complete the table using **I = |VR| / 10 kΩ** and, for forward bias, **VF = Vs − VR**. Explain the difference between the two 5 V readings.

| Diode orientation | Set voltage Vs (V) | Measured VR (V) | Calculated I (mA) | Forward drop VF (V) |
| --- | ---: | ---: | ---: | ---: |
| Forward | 0.40 | | | |
| Forward | 1.00 | | | |
| Forward | 5.00 | | | |
| Reverse | 5.00 | | | — |

Volts divided by kilohms give milliamps. A zero reading can indicate a signal below the digital multimeter’s resolution.

<!-- page -->

## P2 · Half-Wave Rectification

Use the same diode and 10 kΩ resistor. The function generator will emulate the alternating voltage from the wind turbine. The oscilloscope will show the input and the load voltage at the same time.

![Function generator HI and CH1 at X, cathode and CH2 at Y, and the load between Y and G. Function generator LOW and both oscilloscope ground clips connect to G.](assets/half-wave.svg)

*Figure 2. Half-wave rectifier with oscilloscope probe positions. Source — Original MECA-213 drawing.*

### 2.1 · Circuit and instrument setup

1. Confirm that the DC power supply is disconnected. With the **function generator output off**, restore the forward orientation from P1. The banded end of the diode faces the load at **Y**.
2. Connect the function generator’s main output **HI to X** and **LOW to G**. Connect both oscilloscope probe ground clips to **G**. Place the channel 1 (CH1) probe tip at **X** and the channel 2 (CH2) probe tip at **Y**.
3. Set both probes to 10× and match the attenuation settings on the oscilloscope. Use the settings below. If the function generator has only a 50 Ω load setting, start at **4 Vpp** and check the actual voltage on CH1.

| Instrument or control | Setting |
| --- | --- |
| Function generator | Sine wave, 200 Hz, 8 Vpp, 0 V offset, High-Z load setting |
| Oscilloscope inputs | DC coupling, high impedance, 10× probe setting |
| Vertical scale | CH1 at 2 V/div, CH2 at 1 V/div, both zero markers centered |
| Horizontal scale and trigger | 1 ms/div, CH1 rising edge, trigger level near 0 V |

Enable the **function generator output**. Verify that CH1 swings from about **−4 V to +4 V**. If the amplitude is off by a factor of two or ten, check the settings before continuing.

### 2.2 · Waveform measurements

Find one complete input cycle on CH1, from one rising zero crossing to the next. At 200 Hz, one cycle spans **5 ms**, or five horizontal divisions at 1 ms/div. Look at CH2 over the same interval.

Read the load peak from the oscilloscope grid. Count the vertical divisions from the CH2 zero marker to the top of a pulse and multiply by the **CH2 volts per division**. For example, 2.5 divisions at 1 V/div represent 2.5 V.

✏️ **R3 · Half-wave waveform.** Include a screenshot or clear photograph showing both traces, their scales, and at least one full input cycle. Mark one input cycle and the peak load voltage. Which half of the input cycle produces a load pulse? Explain your observation using the orientation of the diode.

**Optional.** Try the oscilloscope’s voltage cursors or automatic peak measurement to refine your grid reading. Check which channel the measurement uses.

Turn **off the function generator output**. Keep the function generator settings for P3.

<!-- page -->

## P3 · Full-Wave Bridge Rectification

### 3.1 · Bridge construction

With the **function generator output off**, disconnect the function generator and oscilloscope probes. Remove the half-wave circuit. Use all four 1N4004 diodes and the same 10 kΩ load. The function generator connects across **X and G**. The load connects across **P and N**.

![Bridge circuit with two cathodes at P, two anodes at N, and the 10 kΩ load connected from P to N. Both oscilloscope ground clips connect to G.](assets/bridge.svg)

*Figure 3. Full-wave bridge and load connections. Source — Original MECA-213 drawing. See the [Analog Devices bridge overview](https://www.analog.com/en/resources/glossary/full-bridge-rectifier.html).*

![Breadboard layout with P and X on opposite sides of row 10 and G and N on opposite sides of row 16. Each diode band marks its cathode.](assets/bridge-breadboard.svg)

*Figure 4. Example breadboard layout. Source — Original MECA-213 drawing. The light stripe on each diode marks its cathode.*

On each numbered row, holes **a–e** form one connected group and **f–j** form another. The center gap separates them. If your breadboard has different labels, follow the node names in Figure 3.

| Diode | Anode · no band | Cathode · band |
| --- | --- | --- |
| D1 | X · h10 | P · c10 |
| D2 | G · b16 | P · b10 |
| D3 | N · i16 | X · i10 |
| D4 | N · h16 | G · c16 |

Connect the **10 kΩ resistor from e10 (P) to f16 (N)**. Check that two bands meet at P and two unbanded leads meet at N. Keep bare leads from touching.

<!-- page -->

### 3.2 · Bridge output measurements

> **Connect both oscilloscope ground clips to G. Never clip either one to P or N.** The oscilloscope ground clips share a connection. Attaching one to N can short part of the bridge through the function generator ground.

1. With the **function generator output off**, connect **HI to X (j10)** and **LOW to G (a16)**. Connect both oscilloscope ground clips to **G (d16 and e16)** using short jumpers.
2. Place the **CH1 tip at P (a10)** and the **CH2 tip at N (j16)**. Set both channels to **1 V/div**, DC coupling, and 10×. Align both zero markers on the same center line. Keep the horizontal scale at **1 ms/div**.
3. Enable the **function generator output** with the P2 settings. If the traces drift, trigger on a rising CH1 edge near +1 V.

The two traces show the voltages at opposite ends of the load. At any instant, **the vertical distance from CH2 up to CH1 gives the load voltage**. Read both traces along the same vertical grid line.

![A vertical arrow between the two traces at the same instant spans two divisions. At 1 volt per division, the voltage across the load is 2 volts.](assets/read-the-grid.svg)

*Figure 5. Example of a single grid reading. Source — Original MECA-213 illustration with sample values.*

Find the widest gap and multiply its height in divisions by the vertical scale. Each time the gap widens and closes, the load receives one pulse. Start where the traces meet and count the pulses over **five horizontal divisions** (one input cycle).

✏️ **R4 · Bridge waveform.** Include one oscilloscope image with both traces and scales visible. Mark a five-division interval, count the load pulses in it, and draw a vertical line showing where you read the peak load voltage. Label the line with your voltage reading.

**Optional.** Use the oscilloscope’s voltage cursors to check the gap at the instant you marked.

### 3.3 · Rectifier comparison

✏️ **R5 · Rectifier trade-offs.** Complete the table from your two images. Which circuit delivers pulses more often? Which gives a higher peak? Relate the peak difference to the number of diodes conducting at once. For the weather station, describe one advantage and one drawback of choosing the bridge.

| Observation | Half-wave rectifier | Bridge rectifier |
| --- | ---: | ---: |
| Load pulses per input cycle | | |
| Peak load voltage (V) | | |

Turn **off the function generator output**. Disconnect the function generator and both oscilloscope probes before connecting the DC power supply.

<!-- page -->

## P4 · Zener Voltage Regulation and Protection

Simulate a gust by increasing the DC power supply voltage. Use the 10 kΩ resistor as the load. Keep actual sensors and microcontrollers disconnected.

![A 100 Ω resistor connects the DC power supply positive terminal to Vout. The 1N5240B cathode is at Vout and its anode is at return. The 10 kΩ load and digital multimeter span the same two points.](assets/zener.svg)

*Figure 6. Zener shunt regulator. Source — Original MECA-213 drawing. Device specifications from the [onsemi 1N5240B data sheet](https://www.onsemi.com/download/data-sheet/pdf/1n5221b-d.pdf).*

> **Change the DC power supply current limit to 30 mA (0.030 A) for P4.** This limits heating if a wiring error places the full input voltage across the 100 Ω resistor.

### 4.1 · Load voltage without the Zener diode

1. With the **DC power supply output off**, remove the bridge. Build Figure 6 **without the Zener diode**. Connect the 100 Ω resistor from the positive DC power supply terminal to Vout and the 10 kΩ load from Vout to the negative terminal.
2. Set the digital multimeter to **DC volts**. Place the red lead at Vout and the black lead at the negative DC power supply terminal. **Leave both leads in place for all three readings.**
3. Set the DC power supply to **12.10 V** and verify the **30 mA** limit. Enable the DC power supply output, read Vout, then switch the DC power supply output off.

### 4.2 · Load voltage with the Zener diode

With the **DC power supply output off**, place the **1N5240B** across the load, banded end at Vout and unbanded end at the negative DC power supply terminal. Keep the 100 Ω resistor in series.

Set the DC power supply to **11.00 V**. Enable the DC power supply output and read Vout. Increase the setting to **12.10 V**, read Vout again, then turn off the DC power supply output.

✏️ **R6 · Output voltage.** Enter the three digital multimeter readings in the table.

| Zener diode | DC power supply setting (V) | Measured Vout (V) |
| --- | ---: | ---: |
| Removed | 12.10 | |
| Installed | 11.00 | |
| Installed | 12.10 | |

✏️ **R7 · Benefits, limits, and applications.** How did adding the Zener affect Vout at 12.10 V? With the Zener installed, how much did Vout change when the input rose by 1.10 V? The 1N5240B is specified at **9.5–10.5 V at a test current of 20 mA**. Can it guarantee a 10.00 V ceiling? Explain the role of the 100 Ω resistor. Give one practical application and explain the benefit.

<!-- page -->

## Before You Leave

1. Turn off the DC power supply output and the function generator output. Disconnect both instruments from the breadboard.
2. Confirm that you saved both oscilloscope images with readable scales and all voltage readings for R2 and R6.
3. Disassemble the circuits. Return the 1N4004 diodes and the 1N5240B to their separate drawers. Give unidentified components to the instructor.
4. Leave the digital multimeter in DC voltage mode. Return the probes and clear the work surface.

## Frequently Asked Questions

### The DC power supply displays CC

Turn off the DC power supply output. Check the resistor values, look for wires sharing a breadboard row unintentionally, and check the diode orientation. Ask the instructor to review the circuit before reapplying power. Do not raise the current limit to clear the warning.

### The oscilloscope displays nearly 16 Vpp for an 8 Vpp setting

A function generator set for a 50 Ω load may deliver twice the displayed amplitude into a high-impedance circuit. Turn off the function generator output, check the load setting, and repeat the input check in P2. If the error is a factor of ten, check both the probe switch and the oscilloscope channel setting.

### The half-wave output is missing or points downward

Verify the input at X. Turn off the function generator output and check that the diode leads are in different connected groups. The band should face Y. Check that the 10 kΩ resistor connects Y to G.

### The two bridge traces appear on opposite sides of zero

Each oscilloscope channel measures one end of the resistor relative to G. Look at the gap between the traces at the same instant. Check that the zero markers coincide, both channels use the same volts per division, and neither channel is inverted. Leave both ground clips at G.

### The bridge shows a large gap during only one half-cycle

Turn off the function generator output and check D1 through D4 against Figure 4. Inspect both sides of the breadboard’s center gap. One reversed or disconnected diode can interrupt one of the two conduction paths.

### The Zener circuit gives a reading below 1 V at both settings

Turn off the DC power supply output and check the band. A forward-biased Zener diode behaves like a forward-biased rectifier diode. Verify that the 100 Ω resistor is in series and that the 10 kΩ load is in parallel with the 1N5240B.

## Instrument References

- [Keysight · Function generator output load termination](https://helpfiles.keysight.com/Standalone_BenchVueSoftware_PW_HelpFiles/PWFGApp/Content/Configure%20Waveforms/Waveform%20Configuration/Output%20Load%20Termination.htm)
- [Tektronix · Oscilloscope grounding and operator protection](https://www.tek.com/en/documents/technical-brief/floating-oscilloscope-measurements-and-operator-protection)

---

[← Lab 0](../Lab00/README.md) · [Table of Contents](../README.md) · [Lab 2 →](../Lab02/README.md)
