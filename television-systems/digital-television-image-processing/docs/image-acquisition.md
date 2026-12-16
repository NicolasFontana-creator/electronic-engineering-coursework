[Resumen](../README.md) · [English](#english)

# De los fotones a los valores RGB

Cada fotodiodo acumula carga durante la exposición. En un CCD típico, los registros desplazan paquetes de carga hasta una o más salidas donde se convierten en tensión. En un CMOS de píxel activo la conversión ocurre localmente y las columnas pueden leerse en paralelo. La uniformidad, el ruido de lectura, el consumo y la velocidad se evalúan para cada sensor.

![CCD transfiere carga q hacia una salida y CMOS lee tensiones V por columnas antes de la digitalización](../assets/figures/readout.svg)

*Esquema conceptual propio de las consignas 2 y 3. Las flechas resumen la lectura. ADC indica conversión analógico-digital.*

Con un mosaico Bayer, cuatro fotositos registran dos muestras verdes, una roja y una azul. El interpolador estima los dos canales faltantes en cada posición. Pasar de 8 bits por fotosito a RGB de 24 bits por píxel aumenta los datos almacenados, sin triplicar la información observada. Otra configuración separa la luz con un prisma y tres sensores.

## English

[Overview](../README.en.md)

### From photons to RGB values

Each photodiode accumulates charge during exposure. A typical CCD shifts charge packets through registers to one or more outputs for voltage conversion. An active-pixel CMOS sensor converts charge locally and can read columns in parallel. Uniformity, read noise, power consumption and speed depend on the sensor design.

![A CCD shifts charge q to an output while CMOS reads column voltages V before digitisation](../assets/figures/readout.svg)

*Original conceptual diagram for questions 2 and 3. Arrows summarise readout. ADC denotes analogue-to-digital conversion.*

In a Bayer mosaic, four photosites record two green samples, one red and one blue. Demosaicing estimates the two missing channels at each position. Converting 8 bits per photosite to 24-bit RGB pixels increases storage without tripling the observed information. An alternative design uses a prism and three sensors.
