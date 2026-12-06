# Diseño de Inversor Monofásico con Modulación SPWM

[Español](README.md) · [English](README.en.md)

**TP 4 · Nicolás Fontana · Matías Masat · UTN Facultad Regional Paraná · 2024**

Diseño propuesto con caracterización experimental de la carga.

## Problema y objetivo

Un inversor convierte una fuente DC en tensión alterna. Se compararon push-pull, medio puente y puente completo. Se eligió el puente H con regulación interna de la componente fundamental mediante pulsos de ancho variable según una referencia sinusoidal.

## Diseño y método

Se ensayó el motor con un transformador de 24 VCA y un shunt de 0,1 Ω. La captura temporal permite comparar tensión y corriente. En modo X–Y, el cociente 30/35 da un ángulo de magnitud arcsen(6/7) ≈ 59°. Para el puente se propusieron MOSFET IRF630N y drivers IR2110, con alimentación flotante bootstrap para los interruptores superiores.

## Resultados y alcance

El informe contiene mediciones de la carga y el esquemático del inversor. El cálculo de bootstrap da 1,38 µF y el grupo propone 22 µF tras aplicar margen. Quedan pendientes la comprobación del refresco bajo SPWM y las mediciones de tensión eficaz, distorsión y comportamiento térmico del puente.

![Tensión y corriente durante el ensayo del motor](figures/motor-waveforms.webp)

*Tensión y corriente durante el ensayo del motor · Informe del grupo, p. 13.*

![Montaje de caracterización de la carga](figures/load-test.webp)

*Montaje de caracterización de la carga · Informe del grupo, p. 12.*

![Esquemático propuesto del inversor](figures/bridge-design.webp)

*Esquemático propuesto del inversor · Informe del grupo, p. 19.*

## Revisión de cálculos y componentes

En p. 13 se divide 0,632 V por dos y luego por 0,1 Ω para obtener 3,16 A. Si la lectura es pico a pico, el resultado es corriente pico; su valor eficaz requeriría conocer la forma de onda. No se adopta como corriente eficaz nominal. En p. 17 la sustitución imprime nF para Qg, aunque el enunciado indica 35 nC. La carga de compuerta se expresa en culombios. Los 50 Hz del cálculo también requieren contrastarse con los intervalos reales de descarga y refresco.

Fuente — *Grupo6_Tp4_V4.pdf · pp. 6–19*.
