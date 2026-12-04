# Validación experimental

Con el sistema desenergizado, el multímetro registró **30,2 Ω** frente a **30 Ω** calculados. Con uno, dos, tres y cuatro módulos, la amplitud diferencial medida fue **5,36 / 4,84 / 4,32 / 3,96 Vpp**, respectivamente (tabla 11).

![Multímetro conectado al prototipo](../assets/measurements/load.webp)

Fotografía del equipo, ilustración 43, p. 49.

| Polarización externa por rama | Reposo calculado | Reposo medido |
|---|---:|---:|
| 220 Ω | 332,3 mV | 320 mV |
| 270 Ω | 276,6 mV | 240 mV |
| 470 Ω | 168,7 mV | 160 mV |

La tabla 13 muestra que sólo 220 Ω superó en banco el objetivo de 250 mV. Los tiempos de transición ascendente/descendente fueron 5,20/6,40 ns; los de establecimiento, 86,40/110,40 ns con tolerancia de ±140 mV (tabla 15).

| Magnitud | Nominal | Medición |
|---|---:|---:|
| Bit UART | 8,68 µs | 8,56 µs |
| DE maestro / esclavo | 540,83 µs cada uno | 584 / 568 µs |
| Transacción | 1,182 ms | 1,361 ms diferencial / 1,368 ms por DE |

![Captura de la consulta y la respuesta sobre el bus](../assets/measurements/transaction.webp)

Ilustración 70, p. 67. Los cursores delimitan la actividad del esclavo. La suma medida en la señal diferencial fue 583 + 212 + 566 = 1361 µs (tabla 16).

![Canales de habilitación de los dos transmisores](../assets/measurements/enable.webp)

Ilustración 73, p. 69. Entre la deshabilitación del maestro y la habilitación del esclavo transcurrieron 216 µs. En la transacción observada las señales DE no se superpusieron.

[ES](./experimental-validation.md) · [EN](./experimental-validation.en.md)
