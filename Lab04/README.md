# Lab 4 — Operational Amplifier Fundamentals

**MECA-213 · Electronics for Mechatronic Systems**  
Rochester Institute of Technology · Spring 2027

## Introduction

A vibration sensor on a conveyor produces a small AC voltage. A recorder needs a larger signal to show the vibration clearly. During normal operation the sensor produces **1 V peak-to-peak**, but a passing load can push it to **5 V peak-to-peak**. A positive sensor voltage must stay positive at the recorder, and even the largest peaks must retain their shape.

You will use a function generator to simulate the sensor and an LM741 operational amplifier (op-amp) to condition its signal. You will choose a gain that makes small vibrations easier to see while keeping the largest vibrations within the amplifier’s output range.

**Learning objectives**

- Establish and verify a bipolar DC power supply with a common reference.
- Build inverting and non-inverting amplifiers using negative feedback.
- Predict and measure voltage gain and phase from two oscilloscope traces.
- Recognize output saturation and change the feedback resistance to restore the waveform.

## Write-Up

> **✏️ Every item that begins with a pencil must appear in your lab report.** Submit one report per team. Use **R1–R8** as your checklist. Include units and label the input, output, and scales on each oscilloscope image.

✏️ **R1 · Title and introduction.** Include the lab title, names, section, and date. Describe the two signal levels in the conveyor application. Why might a gain chosen using only the normal signal be a poor choice for the recorder?

**Results.** Complete R2–R7 as you work. Save two oscilloscope images, one showing inversion and one showing clipping. Keep the gain table and the readings from the large-signal test.

✏️ **R8 · Design recommendation.** Choose a tested circuit and feedback resistance for the recorder. Predict its output for both sensor levels. Use your phase and clipping results to explain why the circuit meets both requirements.

## Pre-lab Requirements

Review peak-to-peak voltage (Vpp), period, and series resistance. Locate pins 2, 3, 4, 6, and 7 in Figure 2. Find the feedback path from the output back to the inverting input in Figure 4.

## Parts, Tools, and Supplies Required

- 1 × LM741CN operational amplifier (DIP-8)
- 3 × 10 kΩ resistors
- 1 × 47 kΩ resistor
- 2 × 0.1 µF ceramic capacitors

<!-- page -->

## P1 · Bipolar Power and Signal Setup

A sine wave centered at 0 V swings above and below that reference. The LM741 needs room to drive its output in both directions. You will connect two 12 V outputs in series and use their junction as the circuit’s **0 V reference**.

### 1.1 · The ±12 V DC power supply

> **Check the rails before connecting the LM741.** Keep the function generator and oscilloscope disconnected during this check. Follow the terminal labels on the GW Instek PST-3202, even if the spacing differs from Figure 1. The chassis ground terminal is separate from the channel terminals.

![Two independent outputs set to 12 V. Connect CH1 positive to CH2 negative for 0 V. CH1 negative gives minus 12 V and CH2 positive gives plus 12 V.](assets/dual-supply.svg)

*Figure 1. PST-3202 connections by terminal label. The link between the two channels sets the 0 V reference.*

1. With the **DC power supply output off**, verify that the display shows **INDEP**. Leave output 3 unused. If the display shows a tracking or parallel mode, return to independent operation before wiring.
2. Select each DC power supply channel in turn using **SHIFT** and its channel key. Use **V SET** and **I SET** to enter **12.00 V** and **0.200 A (200 mA)** for each of channels 1 and 2. Confirm each entry with **ENTER**.
3. Connect **CH1 +** to **CH2 −**. Bring this junction to the circuit as **0 V**. The two free terminals are **CH1 −** and **CH2 +**. Both channel settings remain positive.
4. Set the digital multimeter to DC volts using the voltage and common inputs. Keep its black lead at the 0 V junction. Enable the DC power supply output and check the two free terminals with the red lead.

| Black lead | Red lead | Expected reading |
| --- | --- | ---: |
| 0 V junction | CH2 + | +12 V |
| 0 V junction | CH1 − | −12 V |

✏️ **R2 · Rail verification.** Record both signed readings and identify the two terminals joined at 0 V. Why does the meter show a negative reading even though both channels are set to positive 12 V?

Turn off the **DC power supply output**. If either reading has the wrong sign or magnitude, correct the connections and repeat the check before proceeding.

<!-- page -->

### 1.2 · LM741 pin identification and decoupling

View the IC from above with the notch at the top. Pin 1 is at the upper left. The **−** and **+** signs at pins 2 and 3 describe the signal inputs. Pins 4 and 7 provide power.

![LM741 DIP-8 top view. Pins 2 and 3 are the inverting and non-inverting inputs, 4 is the negative supply, 6 is the output, and 7 is the positive supply. Pins 1, 5, and 8 are unused.](assets/pinout.svg)

*Figure 2. LM741CN pinout. Use the notch or the pin 1 dot to check orientation.*

1. With the **DC power supply output off**, connect pin **7 to +12 V** and pin **4 to −12 V**. Leave pins **1, 5, and 8** open.
2. Connect a **0.1 µF ceramic capacitor** from pin 7 to 0 V and another from pin 4 to 0 V. Place each capacitor close to its supply pin. These capacitors help keep the supply voltages steady as the amplifier responds to the signal.

![One 0.1 µF capacitor between pin 7 and 0 V and one between pin 4 and 0 V.](assets/bypass.svg)

*Figure 3. Each supply pin has its own capacitor to the common reference. Keep both in place through P4.*

### 1.3 · Simulated sensor signal

1. Leave the DC power supply output off. With the **function generator output off**, select **High Z** for the load, then choose a **1.00 kHz sine wave**, **1.00 Vpp**, and **0 V offset**.
2. Connect function generator LOW and both oscilloscope ground clips to the **0 V junction** in Figure 1. Connect oscilloscope channel 1 (CH1) to function generator HI. This point is **Vin**. Leave the CH2 tip free for now.
3. Use 10× probes with matching oscilloscope settings, DC coupling, **200 µs/div** and **200 mV/div** on CH1. Trigger on a rising CH1 edge at 0 V. Enable the function generator output with Vin still disconnected from the amplifier.
4. Check for a sine wave centered at 0 V, about 1 Vpp with a 1 ms period. Turn off the **function generator output** before connecting Vin to the circuit.

> **All oscilloscope ground clips stay at 0 V.** A ground clip on −12 V can short that rail through the instruments’ shared ground. Keep the DC power supply output and function generator output off whenever you change wiring.

<!-- page -->

## P2 · Inverting Amplifier

Negative feedback returns part of the output to the inverting input. When the amplifier operates within its output range, it drives the two input voltages close together. With pin 3 grounded, pin 2 stays close to 0 V. This is often called a **virtual ground**.

### 2.1 · Gain with a 20 kΩ feedback resistance

![Complete inverting amplifier. Vin feeds pin 2 through 10 kΩ. Two 10 kΩ resistors in series connect pin 6 to pin 2. Pin 3 is grounded. Pin 7 goes to plus 12 V and pin 4 to minus 12 V, each bypassed to 0 V.](assets/inv-20k.svg)

*Figure 4. Inverting amplifier with Rin = 10 kΩ and Rf = 20 kΩ. The junction between the two feedback resistors has no other connection.*

1. With both outputs off, connect pin **3** to 0 V. Connect one **10 kΩ** resistor from **Vin to pin 2**. This resistor is Rin. Keep the power connections and capacitors from P1.
2. Connect the other two **10 kΩ** resistors in series from pin **6** back to pin **2**. Together they form Rf. Check that pin 2 has no direct wire to ground.
3. Keep CH1 at **Vin**, on the function generator side of Rin. Connect oscilloscope CH2 to **Vout at pin 6**. Set CH2 to **500 mV/div**. Check that both ground clips are at 0 V.
4. Enable the DC power supply output first, then the function generator output. If the DC power supply shows constant-current mode (CC) or the IC gets hot, turn off both outputs immediately and ask the instructor to check the circuit.

The predicted signed gain is **Av = −Rf / Rin**. Find the measured gain magnitude from **Vout(pp) / Vin(pp)**. The ratio of two peak-to-peak readings is positive. Use the relative timing of the traces to assign the sign.

✏️ **R3 · Inversion and phase.** Save one image with both traces. Include Vin(pp), Vout(pp), the input period T, and the separation Δt between the nearest positive input and output peaks. Use Figure 5 to estimate the phase difference. Explain the sign of the measured gain.

**Reading the grid.** Count the vertical divisions from trough to peak and multiply by that channel’s volts per division. The channels may use different scales. You may also use the oscilloscope’s peak-to-peak measurements or cursors.

<!-- page -->

### 2.2 · Phase measurement and feedback resistance

Use the horizontal grid to measure one period and the separation of the nearest positive peaks. The traces in Figure 5 have been separated vertically for clarity.

![Two vertically separated sinusoidal traces. T is measured between adjacent positive input peaks. Delta t is measured from a positive input peak to the nearest positive output peak.](assets/phase.svg)

*Figure 5. Estimate the phase difference in degrees using 360° × Δt / T. Use the nearest peaks so that Δt is at most half a cycle.*

An inverted waveform has a phase difference near 180°. Two signals with matching positive peaks have a phase difference near 0°. The small phase shift of a real amplifier may be hard to distinguish on this scale.

![Complete inverting amplifier with a 47 kΩ feedback resistor from pin 6 to pin 2. The input still goes through 10 kΩ to pin 2. The non-inverting input stays at 0 V.](assets/inv-47k.svg)

*Figure 6. Higher inverting gain. Replace the entire 20 kΩ feedback pair with one 47 kΩ resistor.*

1. Turn off the function generator output, then the DC power supply output. Replace only Rf as shown. Keep the two 10 kΩ resistors together for P4.
2. Leave Vin at **1.00 Vpp**, **1.00 kHz**, and **0 V offset**. Set CH2 to **1 V/div**. Enable the DC power supply output, then the function generator output.
3. Read Vin(pp) and Vout(pp) again. Estimate the phase difference as in Figure 5. Do the positive output peaks still line up with the negative input peaks?

✏️ **R4 · Feedback resistance.** Complete the first two rows of the table in P3. Show one measured gain calculation. When Rf changes from 20 kΩ to 47 kΩ, by what factor should the gain magnitude change? Compare that prediction with your results.

Turn off the **function generator output** and the **DC power supply output**. Leave the 47 kΩ feedback resistor connected.

<!-- page -->

## P3 · Non-Inverting Amplifier

Move the signal to the non-inverting input while keeping feedback at pin 2. The output must now move in the same direction as the input to keep the two input voltages close together.

### 3.1 · Reconfiguring the input

![Complete non-inverting circuit. Vin connects directly to pin 3, 10 kΩ connects pin 2 to 0 V, and 47 kΩ connects pin 6 to pin 2. The supply rails and both capacitors remain in place.](assets/noninv-47k.svg)

*Figure 7. Non-inverting amplifier. The 10 kΩ resistor now connects pin 2 to 0 V and is labeled Rg.*

1. With both outputs off, remove the direct connection from **pin 3 to 0 V**. Disconnect the Vin end of the 10 kΩ resistor and connect that end to **0 V**. Its other end stays at pin 2.
2. Connect **Vin directly to pin 3**. Keep CH1 at Vin, CH2 at pin 6, and the 47 kΩ feedback resistor between pins 6 and 2.
3. Keep the **1.00 Vpp, 1.00 kHz** sine wave and zero offset. Enable the DC power supply output and then the function generator output. Verify that the traces fit on the screen.
4. Read both peak-to-peak voltages. Estimate the phase difference using the same peak method as in Figure 5. If the peaks line up within one small grid division, describe them as approximately in phase.

### 3.2 · Comparison of closed-loop gains

The predicted gain is **Av = 1 + Rf / Rg**. Compare the last two rows below. Both use the same pair of resistor values.

| Circuit | Rf | Vin (Vpp) | Vout (Vpp) | Predicted Av | Measured Av | Phase |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Inverting | 20 kΩ | | | | | |
| Inverting | 47 kΩ | | | | | |
| Non-inverting | 47 kΩ | | | | | |

✏️ **R5 · Gain and polarity.** Include the completed table with signed gains and phase in degrees. For the two 47 kΩ cases, explain how moving the signal changes the output polarity. Why do the gain magnitudes differ by about one?

Leave the circuit and both outputs unchanged for P4.

<!-- page -->

## P4 · Output Saturation and Recovery

The LM741 has a limited output range. As the requested output approaches a supply rail, the gain equation can predict a voltage that the amplifier cannot produce. The peaks flatten, a form of distortion called **clipping**.

### 4.1 · Large-signal test

1. Keep Figure 7 connected. Predict the ideal output Vpp for a **5.00 Vpp** input. For a sine wave centered at 0 V, each peak is half the peak-to-peak value away from zero.
2. Set CH1 to **1 V/div** and CH2 to **5 V/div**. Center both zero markers. Increase the function generator amplitude to **5.00 Vpp**. Keep 1 kHz and 0 V offset. Confirm that CH1 is still sinusoidal.
3. If a trace reaches the screen edge, increase its volts per division. A flat region that remains visible inside the screen is evidence of clipping.

![An output with flattened peaks and a lower-gain output with rounded peaks. Dashed lines represent the supply rails, not measured clipping levels.](assets/clipping.svg)

*Figure 8. Illustrative output waveforms at the same input level. The positive and negative limits can differ.*

✏️ **R6 · Output limits.** Save one image showing the input and clipped output. Estimate the upper and lower output limits relative to 0 V. Compare them with the ideal positive and negative peaks and the two supply voltages measured in R2.

### 4.2 · Restoring the waveform

![Complete non-inverting circuit with the 47 kΩ feedback resistor replaced by two 10 kΩ resistors in series. Pin 3 receives Vin and pin 2 returns to 0 V through 10 kΩ.](assets/noninv-20k.svg)

*Figure 9. Keep the large input and reduce Rf to 20 kΩ. All other connections stay the same.*

1. Turn off the function generator output, then the DC power supply output. Replace the 47 kΩ resistor with the original **20 kΩ pair**. Keep the 10 kΩ resistor from pin 2 to 0 V.
2. Enable the DC power supply output, then the function generator output. Verify **5.00 Vpp** on CH1. Measure Vout(pp) and inspect both peaks. Check that the positive peaks still align.

✏️ **R7 · Recovery.** Report the new predicted gain and measured output Vpp. Did both peaks recover? Explain why reducing Rf can restore the waveform without changing the input or supply voltages.

<!-- page -->

## Before You Leave

1. Turn off the **function generator output**, then the **DC power supply output**. Disconnect the instruments and remove the link between the two DC power supply channels.
2. Check that you have both signed rail readings, the completed gain table, the two images, and the measurements from P4. Complete your recommendation in R8.
3. Return the LM741 without bending its leads. Return the resistors and capacitors to their drawers and clear the bench.

## Frequently Asked Questions

### Both DC power supply channels show positive voltages

Each channel produces +12 V relative to its own negative terminal. The digital multimeter uses the junction of CH1 + and CH2 − as its reference. Relative to this point, the negative terminal of CH1 is at −12 V. Repeat Figure 1 with the LM741 disconnected if the readings are unexpected.

### The DC power supply enters CC when I connect an instrument

Turn off both outputs immediately. Check that function generator LOW and both oscilloscope ground clips connect to the 0 V junction. Check the polarity at pins 4 and 7. Have the instructor inspect the circuit before restoring power.

### The output stays near one rail with a small input

Turn off both outputs. Check the notch on the LM741 and trace the feedback resistor from pin 6 to pin 2. Feedback to pin 3 can drive the output into saturation. Confirm that both supply rails are present and that pin 2 has a complete feedback path.

### The inverting input reads nearly zero

With negative feedback and a linear output, pin 2 can stay near the voltage at pin 3. In P2, measure Vin at the function generator end of Rin. A direct wire from pin 2 to 0 V would prevent the feedback network from working correctly.

### The input is twice the selected amplitude

Check the function generator load setting. Select High Z, then re-enter the amplitude and offset. Check the attenuation setting on each probe and channel. Confirm that the amplitude is specified in Vpp.

### The output looks clipped even after I lower the gain

First fit both traces on the screen and verify that the input is centered at 0 V. Check the actual Vin(pp) and both rail voltages. Turn off both outputs before checking that the 47 kΩ feedback resistor was removed and the two 10 kΩ resistors are in series.

## References

- [Texas Instruments · LM741 operational amplifier data sheet](https://www.ti.com/lit/ds/symlink/lm741.pdf)
- [GW Instek · PST-3201/3202 DC power supply user manual](https://www.gwinstek.com/en-US/products/downloadSeriesDownNew/7718/1465)
- [Keysight · Function generator output load termination](https://helpfiles.keysight.com/BenchVueSoftware_HDML5HelpFiles/USBModular/FGApp/English/Content/Configure%20Waveforms/Output%20Load%20Termination.htm)

---

[← Lab 3](../Lab03/README.md) · [Table of Contents](../README.md) · [Lab 5 →](../Lab05/README.md)
