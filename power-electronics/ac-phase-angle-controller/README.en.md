# AC Voltage Controller Using Phase-Angle Control

[Español](README.md) · [English](README.en.md)

**Lab 2 · Nicolás Fontana · Matías Masat · UTN Facultad Regional Paraná · 2024**

Implemented and tested prototype.

## Problem and objective

The filament has lower resistance when cold. At 220 V RMS, 42 W corresponds to approximately 0.19 A in steady state. The report estimates inrush using a multiple of the nominal current.

## Design and method

The team compared analog triggering with digital timing. The selected circuit uses a 4N25 zero-crossing detector, Arduino timing and a MOC3011M optotriac driving the power TRIAC. For an ideal resistive load with symmetrical firing at α radians, Vout,rms/Vline,rms = √[1 − α/π + sin(2α)/(2π)]. Filament resistance and brightness vary with temperature.

## Results and scope

The team tested the circuit and assembled the PCB. Oscilloscope captures show the detector output and chopped lamp voltage. For a 0.75 V setpoint the report estimates a 134° delay. The test used a 1:1 isolation transformer and a measurement divider. The evidence covers a laboratory prototype without product certification.

![Controller PCB layout](figures/pcb.webp)

*Controller PCB layout · Team report, p. 14.*

![Zero-crossing detector output](figures/zero-crossing.webp)

*Zero-crossing detector output · Team report, p. 15.*

![Phase-controlled lamp voltage](figures/lamp-voltage.webp)

*Phase-controlled lamp voltage · Team report, p. 16.*

## Calculation and component review

At 50 Hz, 0.02 s equals 20 ms. Page 11 prints 2 ms but correctly uses 55.56 µs per degree. Page 12 identifies BT136-500 and gives 800 V/8 A, while the parts list on p. 16 names BT137. Check the marking and datasheet before relying on those ratings. At 5 V, 10 kΩ corresponds to about 0.5 mA versus 5 µA on p. 9. Optical isolation and measurement attenuation serve different purposes.

Source — *Informe Final Tp2 Grupo 6_V1.pdf · pp. 6–17*.
