# Analog Differential-Amplifier
Differential Amplifier designed in Cadence Virtuoso using GPDK 180nm technology. 5-transistor design with NMOS input pair, PMOS current mirror load and NMOS tail current source. Simulated for DC, AC gain and Transient analysis.

# Differential-Amplifier

Analog Differential Amplifier designed in Cadence Virtuoso using GPDK 180nm technology.

## Circuit
5-transistor design
- M1, M2: NMOS input pair - W=10u, L=180n
- M3, M4: PMOS current mirror load - W=20u, L=180n
- M5: NMOS tail current source

## Specifications
- Supply: 1.8V
- Technology: GPDK 180nm
- Vbias: 0.8V

## Simulations Done
- DC Analysis - All transistors in Saturation
- AC Analysis - Differential Gain ~25-30 dB
- Transient Analysis

## Tools Used
Cadence Virtuoso, ADE L
