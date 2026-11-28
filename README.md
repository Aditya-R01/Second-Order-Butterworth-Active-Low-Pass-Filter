# Second-Order Butterworth Active Low-Pass Filter

![Simulation](https://img.shields.io/badge/Simulation-NI%20Multisim-blue) ![Topology](https://img.shields.io/badge/Topology-Sallen--Key-blue) ![Cutoff](https://img.shields.io/badge/Cutoff-1%20kHz-green)

## 1. Project Overview

This project implements a second-order active low-pass filter using the Sallen-Key topology and a TL081 operational amplifier. The circuit is designed for an approximately 1 kHz Butterworth response to preserve low-frequency sensor signals while attenuating high-frequency interference. The design is evaluated in NI Multisim using time-domain waveforms and Bode magnitude and phase plots.

## 2. Design Specifications

| Parameter | Nominal design value |
|---|---|
| Filter order | 2 |
| Response | Near-Butterworth |
| Natural frequency | 1.001 kHz |
| Passband gain | 1.59 V/V (4.03 dB) |
| Quality factor | 0.709 |
| Asymptotic roll-off | −40 dB/decade |
| Power supply | ±15 V |
| Simulation platform | NI Multisim |

## 3. Circuit Schematic

![Sallen-Key circuit schematic](images/CIRCUIT.png)

The RC network establishes the pole frequency, while the non-inverting amplifier sets the passband gain and quality factor. Negative feedback establishes the amplifier gain; the Sallen-Key frequency-dependent feedback network shapes the second-order response.

## 4. Components Used

| Component | Value / Model | Quantity |
|---|---|---:|
| Operational amplifier | TL081 | 1 |
| R1, R2 | 15.9 kΩ | 2 |
| C1, C2 | 10 nF | 2 |
| Feedback resistor Rf | 5.9 kΩ | 1 |
| Gain resistor RG | 10 kΩ | 1 |
| DC supply | 15 V | 2 |
| Function generator | Virtual | 1 |
| Oscilloscope | Virtual | 1 |
| Bode plotter | Virtual | 1 |

## 5. Theory and Design Calculations

### 5.1 Natural Frequency and Cutoff

For a Sallen-Key low-pass filter:

$$f_0=\frac{1}{2\pi\sqrt{R_1R_2C_1C_2}}$$

For equal resistors and capacitors:

$$f_0=\frac{1}{2\pi RC}$$

Selecting C = 10 nF for a target frequency of 1 kHz gives:

$$R=\frac{1}{2\pi(1000)(10\times10^{-9})}\approx15.9\,\text{k}\Omega$$

The nominal natural frequency is approximately 1001 Hz. For an ideal Butterworth response, the natural frequency equals the −3 dB cutoff frequency. With the selected rounded component values, the cutoff is approximately 1.004 kHz.

### 5.2 Passband Gain

$$K=1+\frac{R_f}{R_G}=1+\frac{5.9}{10}=1.59$$

$$G_{dB}=20\log_{10}(1.59)\approx4.03\,\text{dB}$$

For an ideal equal-component Butterworth design:

$$K=3-\sqrt{2}\approx1.586$$

### 5.3 Quality Factor

$$Q=\frac{1}{3-K}=\frac{1}{3-1.59}\approx0.709$$

This closely approximates the ideal Butterworth quality factor of 0.7071, giving a nearly maximally flat passband.

### 5.4 Transfer Function

$$H(s)=\frac{K}{s^2R^2C^2+sRC(3-K)+1}$$

The equivalent standard second-order form is:

$$H(s)=\frac{K\omega_0^2}{s^2+\frac{\omega_0}{Q}s+\omega_0^2}$$

where $\omega_0=2\pi f_0$.

The two poles produce an asymptotic attenuation slope of **−40 dB/decade (−12 dB/octave)**.

## 6. Simulation Methodology

1. Construct the Sallen-Key circuit in NI Multisim using the listed components.
2. Supply the TL081 with +15 V and −15 V.
3. Apply a sinusoidal input of nominally 1 V peak and zero DC offset.
4. Connect oscilloscope channels to the input and output.
5. Evaluate the response at 100 Hz, near cutoff, and 10 kHz.
6. Use the Bode plotter or AC analysis to evaluate magnitude and phase over frequency.

## 7. Simulation Results and Analysis

### 7.1 Passband Response — 100 Hz

![100 Hz simulation](images/RESULT@100.png)

At 100 Hz, the signal lies well within the passband. The theoretical output for a 1 V peak input is approximately 1.59 V peak.

### 7.2 Cutoff Frequency Response

![Cutoff frequency simulation](images/CUTOFF_RESULT.png)

Near 1 kHz, the gain is approximately 3 dB below the passband level. The expected output is approximately 1.13 V peak for a 1 V peak input. Because the passband gain is 4.03 dB, the absolute gain at cutoff is approximately +1.02 dB, not −3 dB.

### 7.3 Stopband Response — 10 kHz

![10 kHz simulation](images/RESULT@10k.png)

At 10 kHz, the theoretical output is approximately 15.9 mV peak for a 1 V peak input, demonstrating strong high-frequency attenuation relative to the passband.

### 7.4 Bode Magnitude Response

![Bode magnitude plot](images/BODEPLOT_MAG.png)

The nominal response has a nearly flat passband, a transition near 1 kHz, and an asymptotic slope of −40 dB/decade. The cutoff should be identified relative to the passband gain.

### 7.5 Bode Phase Response

![Bode phase plot](images/BODEPLOT_PHASE.png)

The ideal phase response approaches 0° at low frequencies, equals −90° at the natural frequency, and approaches −180° at high frequencies. The practical TL081 model may introduce additional phase lag.

### 7.6 Theoretical Frequency Response

For a 1 V peak sinusoidal input, the following approximate values are calculated using the nominal 1 kHz Butterworth response and a gain of 1.59 V/V.

| Frequency | Expected output (peak) | Absolute gain |
|---:|---:|---:|
| 100 Hz | 1.59 V | 4.03 dB |
| 500 Hz | 1.54 V | 3.77 dB |
| 1 kHz | 1.12 V | 1.02 dB |
| 2 kHz | 386 mV | −8.28 dB |
| 5 kHz | 63.5 mV | −23.94 dB |
| 10 kHz | 15.9 mV | −35.97 dB |
| 100 kHz | 0.159 mV | −75.97 dB |

These are theoretical predictions, not readings extracted from the simulation screenshots. The screenshots provide the simulation evidence; exact measured values can be recorded separately.

## 8. Practical Application: Sensor Noise Attenuation

A potential application is filtering a 100 Hz sensor signal contaminated by 10 kHz interference. For a desired input of 1 V peak and interference of 0.5 V peak, the ideal filter predicts:

| Signal | Input peak | Predicted output peak |
|---|---:|---:|
| Desired signal (100 Hz) | 1 V | 1.59 V |
| Interference (10 kHz) | 0.5 V | 7.95 mV |

The interference is attenuated by approximately 40 dB relative to the passband gain. This is an illustrative application calculation, not a separately verified mixed-signal experiment.

## 9. Engineering Considerations

- Resistor and capacitor tolerances affect pole frequency and quality factor.
- Finite op-amp gain-bandwidth product and phase shift affect the high-frequency response.
- Slew rate, output swing and input common-mode range constrain usable signal amplitudes.
- The filter has a non-unity passband gain, which must be considered in downstream signal conditioning.

## 10. Applications

- Sensor signal conditioning
- Biomedical signal acquisition
- Analog noise suppression
- Anti-aliasing before ADCs, where the sampling rate and attenuation requirements permit
- Industrial instrumentation and data acquisition

## 11. Skills Demonstrated

Analog circuit design, operational amplifier feedback, active filter synthesis, transfer function analysis, frequency-domain analysis, Bode plots, quality factor calculation and NI Multisim simulation.

## 12. Conclusion

The second-order Sallen-Key circuit is designed to achieve a near-Butterworth response with a cutoff near 1 kHz, a passband gain of 1.59 V/V and an asymptotic roll-off of −40 dB/decade. The included circuit, time-domain and Bode plot screenshots document the simulation workflow. Hardware validation and quantitative comparison of measured and theoretical results are potential future extensions.

## 13. References

- [Texas Instruments — TL081 operational amplifier](https://www.ti.com/product/TL081)
- [NI Multisim](https://www.ni.com/en/shop/electronic-test-instrumentation/application-software-for-electronic-test-and-instrumentation-category/what-is-multisim.html)

