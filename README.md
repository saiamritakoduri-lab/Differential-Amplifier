# Analog Differential-Amplifier
Differential Amplifier designed in Cadence Virtuoso using GPDK 180nm technology. 5-transistor design with NMOS input pair, PMOS current mirror load and NMOS tail current source. Simulated for DC, AC gain and Transient analysis.

# Analog CMOS Differential Amplifier

Design and Simulation Analysis of a CMOS Differential Amplifier using Cadence Virtuoso.

Analog IC Design Mini Project - Department of Electronics and Communication Engineering

## Circuit Overview

CMOS Differential Amplifier with:
- Matched NMOS input differential pair
- Active load (PMOS current mirror)
- NMOS tail / bias current source

The amplifier amplifies the voltage difference between two inputs and rejects common-mode signals.

## Design Parameters

- Technology: GPDK 180nm
- Supply Voltage (VDD): 2.5V
- Tail / Bias Current: 30 uA
- Load Configuration: Active load
- Input Pair: Matched pair
- Load Pair: Matched pair

## Simulation Results

| Analysis | Parameter | Measured Result |
| --- | --- | --- |
| DC | Output bias voltage | 2.7 V |
| DC | Tail / branch current | 30 uA |
| AC | Midband gain | 47 dB |
| AC | Bandwidth / cutoff | 2.0 MHz |
| Transient | Output amplitude / swing | 0.8 V |
| Transient | Time-domain gain | 160 V/V |

All MOSFETs are biased in Saturation region.

## Simulations Done

- DC Operating-Point Analysis - to verify biasing and operating region
- AC Analysis - to determine gain and frequency response
- Transient Analysis - to observe time-domain amplified response


## Report
Full detailed report is available in `report.pdf`

## Tools Used
- Cadence Virtuoso
- ADE L
- Spectre Simulator
- GPDK 180nm Process

## References
- B. Razavi, Design of Analog CMOS Integrated Circuits
- P. E. Allen and D. R. Holberg, CMOS Analog Circuit Design
