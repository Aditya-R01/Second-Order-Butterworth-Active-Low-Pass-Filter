# Second-Order Butterworth Active Low-Pass Filter

A unity-gain Sallen-Key active low-pass filter designed and simulated in NI Multisim using the TL081 operational amplifier. The circuit is intended for sensor signal conditioning and high-frequency noise attenuation.

## Objective

Design a second-order Butterworth filter with a cutoff near 1 kHz, a maximally flat passband, unity DC gain and an asymptotic roll-off of −40 dB/decade. Evaluate its time-domain and frequency-domain response.

## Circuit schematic

![Multisim circuit schematic](images/CIRCUIT.png)

The TL081 is configured as a voltage follower. Two equal resistors and unequal capacitors establish the Butterworth response. C1 denotes the feedback capacitor from the resistor junction to the output, and C2 denotes the capacitor from the non-inverting input to ground.

## Components and design specifications

| Component | Value | Quantity |
|---|---|---:|
| Operational amplifier | TL081 | 1 |
| R1, R2 | 10 kΩ | 2 |
| C1 (feedback capacitor) | 22 nF | 1 |
| C2 (grounded capacitor) | 11 nF | 1 |
| DC supplies | ±15 V | 2 rails |
| Function generator | Virtual | 1 |
| Oscilloscope | Virtual | 1 |
| Multimeter | Virtual | 1 |
| Bode plotter | Virtual | 1 |

## Design calculations

For the unity-gain Sallen-Key topology with the capacitor definitions above:

$$H(s)=\frac{1}{R_1R_2C_1C_2s^2+(R_1+R_2)C_2s+1}$$

### Cutoff frequency

$$f_c=\frac{1}{2\pi\sqrt{R_1R_2C_1C_2}}\approx 1023.1\ \text{Hz}$$

### Quality factor

$$Q=\frac{\sqrt{R_1R_2C_1C_2}}{(R_1+R_2)C_2}$$

For equal resistors:

$$Q=\frac{1}{2}\sqrt{\frac{C_1}{C_2}}=\frac{1}{\sqrt{2}}\approx0.7071$$

This is the ideal Butterworth quality factor. The natural frequency therefore equals the −3 dB cutoff frequency in the ideal model.

### Gain and frequency response

The voltage follower provides unity passband gain (0 dB).

$$|H(f)|=\frac{1}{\sqrt{1+(f/f_c)^4}}$$

$$G_{dB}=20\log_{10}|H(f)|$$

For a sinusoidal input of 1 V peak:

$$V_{out,RMS}=\frac{|H(f)|}{\sqrt{2}}$$

The theoretical high-frequency roll-off is −40 dB/decade (−12 dB/octave).

## Simulation setup

- Supply the TL081 with ±15 V.
- Connect the function generator positive terminal to the input and COM to ground; leave the negative terminal unused.
- Set a sinusoidal input of 1 V peak with zero DC offset.
- Connect oscilloscope channels to input and output and measure output AC RMS with the multimeter.
- Connect Bode plotter IN+ to input, OUT+ to output, and both negative terminals to ground.
- Use a logarithmic sweep from 10 Hz to 100 kHz; inspect magnitude and phase separately.

## Simulation results

### 1. Passband response — 100 Hz

![100 Hz simulation](images/RESULT@100.png)

The recorded output is **707.047 mV RMS**, consistent with unity-gain passband operation. The ideal calculated output is approximately 707.075 mV RMS, giving an error of approximately 0.004%.

### 2. Cutoff frequency response — approximately 1.023 kHz

![Cutoff frequency simulation](images/CUTOFF_RESULT.png)

At cutoff, the theoretical output is 0.707 V peak or 500 mV RMS, corresponding to −3.01 dB and −90° phase shift. The screenshot documents the cutoff test; its exact measured reading is not transcribed here.

### 3. Stopband response — 10 kHz

![10 kHz simulation](images/RESULT@10k.png)

The ideal output is approximately 7.40 mV RMS, corresponding to −39.60 dB gain. This illustrates the expected strong attenuation of high-frequency signals. The exact simulated reading has not been transcribed.

### 4. Bode magnitude response

![Bode magnitude plot](images/BODEPLOT_MAG.png)

Expected characteristics: approximately 0 dB passband gain, −3 dB at 1.023 kHz and an asymptotic −40 dB/decade slope.

### 5. Bode phase response

![Bode phase plot](images/BODEPLOT_PHASE.png)

The ideal phase approaches 0° at low frequencies, equals −90° at cutoff and approaches −180° at high frequencies.

## Theoretical versus simulated results

All theoretical values below assume a 1 V peak sinusoidal input and ideal components. A dash indicates that a numerical simulation reading was not supplied.

| Frequency | Ideal output (mV RMS) | Simulated output (mV RMS) | Ideal gain (dB) |
|---:|---:|---:|---:|
| 100 Hz | 707.075 | 707.047 | −0.0004 |
| 500 Hz | 687.76 | — | −0.24 |
| 1 kHz | 511.4 | — | −2.81 |
| 1.0231 kHz | 500.00 | — | −3.01 |
| 2 kHz | 179.0 | — | −11.93 |
| 5 kHz | 29.6 | — | −27.57 |
| 10 kHz | 7.40 | — | −39.60 |
| 100 kHz | 0.074 | — | −79.60 |

## Debugging and validation

During initial testing at 500 Hz, the function generator was connected between its positive and negative terminals instead of positive and COM. This produced an effective input of 2 V peak. The measured output was 1.375 V RMS, compared with approximately 1.376 V RMS theoretically. After correcting the connection, the 100 Hz test confirmed the expected unity-gain response. This initial reading is not included in the 1 V peak observation table.

## Engineering considerations

- Component tolerances affect cutoff frequency and quality factor.
- The TL081's finite gain-bandwidth product and slew rate can cause deviations from the ideal response.
- Supply headroom, input common-mode range and output swing must be considered in hardware implementation.
- A mixed-frequency input test and component tolerance analysis are possible extensions; they are not claimed as completed here.

## Applications

Sensor signal conditioning, analog noise filtering, biomedical instrumentation and anti-aliasing before data acquisition (subject to system-specific attenuation requirements).

## Repository structure

```text
.
├── README.md
└── images/
    ├── CIRCUIT.png
    ├── RESULT@100.png
    ├── CUTOFF_RESULT.png
    ├── RESULT@10k.png
    ├── BODEPLOT_MAG.png
    └── BODEPLOT_PHASE.png
```

Include the original Multisim design file in the repository root.

## Conclusion

The unity-gain Sallen-Key design achieves a theoretical Butterworth cutoff of approximately 1.023 kHz with Q = 0.7071. The recorded 100 Hz simulation agrees closely with the calculated passband response. The accompanying screenshots document the circuit, cutoff and stopband tests, and Bode magnitude and phase analysis. Hardware validation is outside the scope of this simulation project.

## References

- [Texas Instruments — TL081 product information](https://www.ti.com/product/TL081)
- [NI Multisim](https://www.ni.com/en/shop/electronic-test-instrumentation/application-software-for-electronic-test-and-instrumentation-category/what-is-multisim.html)
