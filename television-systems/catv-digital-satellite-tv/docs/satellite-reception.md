# Arquitectura de Recepción de Televisión Satelital

Para ARSAT-1, a 71,8° O en banda Ku, el informe calcula desde Paraná un **azimut geográfico de 339,2°**, una **elevación de 51,0°** y un giro del LNB de **17,6°** según la vista del esquema. Son valores de apuntamiento teórico.

![Recorrido de la señal Ku desde ARSAT-1 hasta el televisor y control del LNB por coaxial](../assets/diagrams/receiver.webp)

*Recorrido de la señal Ku desde ARSAT-1 hasta el televisor y control del LNB por coaxial · Nicolás Nahuel Fontana, TFI 2026, il. 21, p. 20.*

La antena parabólica concentra la señal en el LNB. Este amplifica y convierte la portadora a frecuencia intermedia. El receptor DVB-S/DVB-S2 demodula, corrige errores y decodifica el programa seleccionado para el televisor.

![Apuntamiento calculado desde Paraná y giro ilustrativo del LNB](../assets/diagrams/pointing.webp)

*Apuntamiento calculado desde Paraná y giro ilustrativo del LNB · Nicolás Nahuel Fontana, TFI 2026, il. 26, p. 27.*

### Conversión y control

La posición aparente de un satélite geoestacionario permite utilizar un reflector fijo. El azimut se mide desde el norte geográfico, la elevación desde el horizonte y el giro del LNB alinea los ejes de polarización. El sentido del giro depende del punto de vista.

| Parámetro típico del LNB universal | Valor de la tabla 2, p. 21 |
|---|---|
| Entrada Ku | 10,70–12,75 GHz |
| Osciladores locales | 9,75 y 10,60 GHz |
| Frecuencia intermedia | 950–2150 MHz |
| Polarización y banda | 13/18 VCC para vertical/horizontal y tono de 22 kHz para seleccionar oscilador |

La frecuencia intermedia corresponde a la diferencia absoluta entre portadora y oscilador local. El coaxial de 75 Ω conduce la FI hacia el receptor y la alimentación y las órdenes hacia el LNB. HDMI o RCA permiten entregar el programa al televisor.

**Nota de trazabilidad.** Las ilustraciones 22 y 26 corresponden al caso ARSAT-1. La URL de SatLex incluida en la bibliografía del TFI contiene 81° O, otra posición orbital. Los valores indicados proceden de las figuras y se conserva aquí la discrepancia.

Fuente · Nicolás Nahuel Fontana, TFI Sistemas de Televisión, UTN-FRP, 2026, pp. 19–21 y 27. [Volver al índice](../README.md)
