# MIG/MAG Wire Feed Speed Controller

[Español](README.md) · [English](README.en.md)

**Lab 1 · Nicolás Fontana · Matías Masat · UTN Facultad Regional Paraná · 2024**

Implemented and tested prototype.

## Problem and objective

In MIG/MAG welding, rollers feed the consumable electrode into the arc. Wire feed depends on DC motor speed. Starting, unloaded and loaded current waveforms were recorded using a 0.22 Ω shunt.

## Design and method

A rectifier bridge supplies the power stage. Zero-crossing detection synchronizes the Arduino Uno, which reads the setpoint and delays the gate pulse each half-cycle. The SCR thus controls average motor voltage. The team compared analog and digital control and used input and output optocouplers to isolate noise-sensitive stages. The report includes PC817 and 4N25 devices, a KiCad schematic and the fabricated board.

## Results and scope

At 24 V the team reported 0.986 A unloaded and 1.17 A under load. Traces at the midpoint of the potentiometer show how conduction changes when the motor is connected. The report demonstrates electrical control but gives no calibrated wire-speed curve.

![Controller PCB](figures/pcb.webp)

*Controller PCB · Team report, p. 18.*

![KiCad control and power schematic](figures/schematic.webp)

*KiCad control and power schematic · Team report, p. 18.*

![Unloaded motor current](figures/motor-current.webp)

*Unloaded motor current · Team report, p. 9.*

## Calculation and component review

The table on p. 8 gives 0.264 V across 0.22 Ω, yielding 1.20 A versus the reported 1.17 A. The unloaded result agrees with 0.217/0.22 ≈ 0.986 A. The text and conclusions identify BT152, while figures 16–17 are captioned BT156. Confirming the part requires checking the prototype marking.

Source — *Informe Final Tp1 Grupo6_V6.pdf · pp. 7–22*.
