# Regulador de Velocidad de Alambre para Soldadoras MIG/MAG

[Español](README.md) · [English](README.en.md)

**TP 1 · Nicolás Fontana · Matías Masat · UTN Facultad Regional Paraná · 2024**

Prototipo implementado y ensayado.

## Problema y objetivo

En MIG/MAG, los rodillos impulsan el electrodo consumible hacia el arco. El caudal de alambre depende de la velocidad del motor DC. Para dimensionar el control se midió la corriente mediante un shunt de 0,22 Ω en arranque, vacío y carga.

## Diseño y método

El puente rectificador alimenta la etapa de potencia. La detección de cruce por cero sincroniza al Arduino Uno, que lee la consigna y retrasa el pulso de compuerta en cada semiciclo. El SCR controla así la tensión media del motor. El grupo comparó el control analógico con el digital y utilizó optoacopladores en la entrada y la salida para separar las etapas sensibles al ruido. El informe incluye PC817 y 4N25, un esquema KiCad y la placa fabricada.

## Resultados y alcance

A 24 V, el grupo informó 0,986 A en vacío y 1,17 A con carga. Las capturas con el potenciómetro a mitad de recorrido muestran cómo cambia la conducción al conectar el motor. Se verificó la actuación eléctrica; el informe no aporta una curva calibrada de velocidad de alambre.

![PCB del regulador](figures/pcb.webp)

*PCB del regulador · Informe del grupo, p. 18.*

![Esquemático KiCad del control y potencia](figures/schematic.webp)

*Esquemático KiCad del control y potencia · Informe del grupo, p. 18.*

![Corriente del motor en vacío](figures/motor-current.webp)

*Corriente del motor en vacío · Informe del grupo, p. 9.*

## Revisión de cálculos y componentes

La tabla de p. 8 da 0,264 V sobre 0,22 Ω: la división da 1,20 A frente a los 1,17 A publicados. En vacío, 0,217/0,22 ≈ 0,986 A. El texto y las conclusiones identifican BT152, pero los pies de las figs. 16–17 dicen BT156. La identificación definitiva requiere leer el marcado del prototipo.

Fuente — *Informe Final Tp1 Grupo6_V6.pdf · pp. 7–22*.
