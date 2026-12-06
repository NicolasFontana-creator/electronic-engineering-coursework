# Revisión técnica de los informes del Grupo 6

Nicolás Fontana · Matías Masat · UTN Facultad Regional Paraná · 2024

## TP 1 · Regulador de Velocidad de Alambre para Soldadoras MIG/MAG

La tabla de p. 8 da 0,264 V sobre 0,22 Ω: la división da 1,20 A frente a los 1,17 A publicados. En vacío, 0,217/0,22 ≈ 0,986 A. El texto y las conclusiones identifican BT152, pero los pies de las figs. 16–17 dicen BT156. La identificación definitiva requiere leer el marcado del prototipo.

Fuente: *Informe Final Tp1 Grupo6_V6.pdf · pp. 7–22*.

## TP 2 · Controlador de Tensión de CA por Ángulo de Fase

A 50 Hz, 0,02 s equivalen a 20 ms; la p. 11 imprime 2 ms pero calcula correctamente 55,56 µs por grado. La p. 12 indica BT136-500 y valores de 800 V/8 A, mientras la lista de p. 16 identifica BT137. Verificar marcado y hoja de datos antes de usar esos límites. A 5 V, 10 kΩ implican aproximadamente 0,5 mA, frente a 5 µA en p. 9. La aislación óptica y el divisor de medida cumplen funciones distintas.

Fuente: *Informe Final Tp2 Grupo 6_V1.pdf · pp. 6–17*.

## TP 3 · Diseño e Implementación de un Convertidor DC-DC Buck

En p. 19 los extremos de D están rotulados al revés: con el modelo del informe, 68,5 % a 10 V es el máximo y 22,83 % a 30 V es el mínimo. Con los valores impresos, L = 30·0,2283·(1−0,2283)/(0,15·150000) ≈ 235 µH. Los 330 µH seleccionados y los 470 µH utilizados corresponden a etapas distintas. El 73 % es una hipótesis de catálogo; 4,8 V representa un error de −4 %, no una medición de eficiencia. Faltan potencias de entrada/salida y un barrido completo de carga para demostrar rendimiento y cumplimiento.

Fuente: *Grupo6_Tp3_V7.1.pdf · pp. 15–25, 29–32*.

## TP 4 · Diseño de Inversor Monofásico con Modulación SPWM

En p. 13 se divide 0,632 V por dos y luego por 0,1 Ω para obtener 3,16 A. Si la lectura es pico a pico, el resultado es corriente pico; su valor eficaz requeriría conocer la forma de onda. No se adopta como corriente eficaz nominal. En p. 17 la sustitución imprime nF para Qg, aunque el enunciado indica 35 nC. La carga de compuerta se expresa en culombios. Los 50 Hz del cálculo también requieren contrastarse con los intervalos reales de descarga y refresco.

Fuente: *Grupo6_Tp4_V4.pdf · pp. 6–19*.
