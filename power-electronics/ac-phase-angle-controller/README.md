# Controlador de Tensión de CA por Ángulo de Fase

[Español](README.md) · [English](README.en.md)

**TP 2 · Nicolás Fontana · Matías Masat · UTN Facultad Regional Paraná · 2024**

Prototipo implementado y ensayado.

## Problema y objetivo

El filamento presenta menor resistencia en frío. A 220 V eficaces, 42 W corresponden a unos 0,19 A en régimen. La corriente de arranque del informe es una estimación basada en un múltiplo de la nominal.

## Diseño y método

Se compararon disparo analógico y temporización digital. El diseño elegido usa un 4N25 para detectar el cruce por cero, Arduino para temporizar y un opto-TRIAC MOC3011M para disparar el TRIAC de potencia. Para una carga resistiva ideal y un disparo simétrico a α radianes, Vsal,rms/Vred,rms = √[1 − α/π + sen(2α)/(2π)]. El brillo y la resistencia del filamento varían con su temperatura.

## Resultados y alcance

El grupo probó el circuito y montó la PCB. El osciloscopio registra el detector y la tensión recortada sobre la lámpara. Para 0,75 V de consigna, el informe estima 134° de retardo. El ensayo utilizó un transformador de aislación 1:1 y un divisor de medida. El alcance es un prototipo de laboratorio sin certificación de producto.

![Trazado de la PCB del controlador](figures/pcb.webp)

*Trazado de la PCB del controlador · Informe del grupo, p. 14.*

![Salida del detector de cruce por cero](figures/zero-crossing.webp)

*Salida del detector de cruce por cero · Informe del grupo, p. 15.*

![Tensión recortada sobre la lámpara](figures/lamp-voltage.webp)

*Tensión recortada sobre la lámpara · Informe del grupo, p. 16.*

## Revisión de cálculos y componentes

A 50 Hz, 0,02 s equivalen a 20 ms; la p. 11 imprime 2 ms pero calcula correctamente 55,56 µs por grado. La p. 12 indica BT136-500 y valores de 800 V/8 A, mientras la lista de p. 16 identifica BT137. Verificar marcado y hoja de datos antes de usar esos límites. A 5 V, 10 kΩ implican aproximadamente 0,5 mA, frente a 5 µA en p. 9. La aislación óptica y el divisor de medida cumplen funciones distintas.

Fuente — *Informe Final Tp2 Grupo 6_V1.pdf · pp. 6–17*.
