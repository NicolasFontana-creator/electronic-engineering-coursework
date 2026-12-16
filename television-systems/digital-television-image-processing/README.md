# Televisión Digital: Procesamiento de Imagen y Compresión de Video

[Español](README.md) · [English](README.en.md)

**Nicolás Nahuel Fontana** · Sistemas de Televisión · TP N.º 7 · 2026

Ingeniería Electrónica · Universidad Tecnológica Nacional, Facultad Regional Paraná · Docente Ing. Carlos Granero.

¿Cuántos datos hacen falta para transmitir una imagen en color? El objetivo de este análisis documental es seguir la señal desde la captación hasta el transporte e identificar qué información se conserva, qué se estima y qué se descarta. Las cifras son ejemplos del material de clase, sin ensayos propios.

## Guía de lectura

- [De la señal analógica al múltiplex digital](docs/analog-vs-digital.md)
- [De los fotones a los valores RGB](docs/image-acquisition.md)
- [Luma y submuestreo de crominancia](docs/chroma-subsampling.md)
- [Compresión espacial y temporal](docs/video-compression.md)
- [MPEG-2 Video frente a H.264/AVC](docs/codec-comparison.md)

![Muestras por componente en cuatro columnas y dos filas. La luma mantiene ocho muestras en los tres formatos](assets/figures/chroma.svg)

*Diagrama propio de recuentos, sin fijar la posición de fase de la crominancia.*

| Formato | Y′ + Cb + Cr en 4 × 2 | Bits por píxel a 8 bits por muestra |
| --- | --- | --- |
| 4:4:4 | 8 + 8 + 8 | 24 |
| 4:2:2 | 8 + 4 + 4 | 16 |
| 4:2:0 | 8 + 2 + 2 | 12 |

En 4:2:2 se reduce a la mitad la resolución horizontal del color. En 4:2:0 también se reduce la vertical. El filtrado previo limita el aliasing. El ahorro aprovecha la menor sensibilidad al detalle cromático, pero puede afectar bordes de color y rótulos. Es una decisión de muestreo anterior a la codificación.

## Conclusiones

El paso de 4:4:4 a 4:2:0 reduce a la mitad las muestras del ejemplo, con pérdida de detalle cromático. La predicción temporal ahorra bits por otro mecanismo, al describir los cambios entre imágenes. Distinguir ambos procesos permite evaluar la calidad y la capacidad del múltiplex por separado.

## Bibliografía

- Nicolás Nahuel Fontana (2026). *TP N.º 7 – Televisión Digital*. UTN-FRP, pp. 2–11. *Clase Televisión Digital – parte 1* · *Compresión de video para la televisión*.
- [Basler · YUV](https://www.baslerweb.com/en-in/learning/yuv-color-coding/) · [Hamamatsu · CCD, EM-CCD & CMOS](https://camera.hamamatsu.com/eu/en/learn/technical_information/thechnical_guide/visual_guide.html) · [Teledyne · CCD vs CMOS](https://www.teledynevisionsolutions.com/learn/learning-center/imaging-fundamentals/ccd-vs-cmos/).
- [ITU-R BT.601](https://www.itu.int/rec/R-REC-BT.601) · [ITU-T H.222.0](https://www.itu.int/rec/T-REC-H.222.0) · [ITU-T H.262](https://www.itu.int/rec/T-REC-H.262) · [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264).
- [Argentina · Resolución 7/2013, anexos I y II](https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-7-2013-218527).
