# Single-Phase Inverter Design Using SPWM

[Español](README.md) · [English](README.en.md)

**Lab 4 · Nicolás Fontana · Matías Masat · UTN Facultad Regional Paraná · 2024**

Proposed design with experimental load characterization.

## Problem and objective

An inverter converts DC into AC. The team compared push-pull, half-bridge and full-bridge topologies. The proposed H-bridge regulates the fundamental internally by varying pulse width against a sinusoidal reference.

## Design and method

The motor was tested with a 24 V AC transformer and a 0.1 Ω shunt. Time-domain traces compare voltage and current. In X–Y mode, the ratio 30/35 yields a phase-angle magnitude of arcsin(6/7) ≈ 59°. The proposed bridge uses IRF630N MOSFETs and IR2110 drivers with a floating bootstrap supply for the high-side switches.

## Results and scope

The report includes load measurements and the inverter schematic. The bootstrap calculation gives 1.38 µF and the team proposes 22 µF after allowing margin. Bootstrap refresh under SPWM, output RMS voltage, distortion and bridge temperature remain to be verified.

![Voltage and current during the motor test](figures/motor-waveforms.webp)

*Voltage and current during the motor test · Team report, p. 13.*

![Load characterization setup](figures/load-test.webp)

*Load characterization setup · Team report, p. 12.*

![Proposed inverter schematic](figures/bridge-design.webp)

*Proposed inverter schematic · Team report, p. 19.*

## Calculation and component review

Page 13 halves 0.632 V and divides by 0.1 Ω to obtain 3.16 A. If the reading is peak-to-peak, this is peak current; RMS requires the waveform. The result is not established as rated RMS current. Page 17 substitutes nF for Qg although the input is 35 nC. Gate charge is expressed in coulombs. The assumed 50 Hz must also be checked against actual discharge and recharge intervals.

Source — *Grupo6_Tp4_V4.pdf · pp. 6–19*.
