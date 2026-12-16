[Resumen](../README.md) · [English](#english)

# Compresión espacial y temporal

La consigna 4 (p. 8) compara señales de origen con flujos comprimidos. La tasa de línea HD-SDI incluye estructura de interfaz y no equivale solo a píxeles activos.

| Señal | Referencia sin comprimir | Ejemplo comprimido |
| --- | --- | --- |
| SD de 8 bits | 216 Mbit/s | MPEG-2 de 2 a 7 Mbit/s |
| HD 1080i, HD-SDI | 1,485 Gbit/s | MPEG-2 ≈ 20 Mbit/s |
| HD 1080i, HD-SDI | 1,485 Gbit/s | AVC ≈ 10 Mbit/s |
| PCM estéreo, 48 kHz, 16 bits | 1,536 Mbit/s | ≈ 192 kbit/s |

**Revisión de la tabla original.** El informe imprime «4:4:2». Interpretamos 4:2:2 porque con BT.601 se obtienen (13,5 + 6,75 + 6,75) × 8 = 216 Mbit/s. Para PCM, 48 000 × 16 × 2 = 1 536 000 bit/s. Las cifras comprimidas son orientativas.

La compresión sin pérdida permite recuperar las muestras exactamente. En un codificador con pérdida, la transformada discreta del coseno (DCT) concentra energía en pocos coeficientes en regiones suaves. La cuantificación reduce precisión y el codificador de entropía asigna menos bits a los símbolos frecuentes. En audio, el enmascaramiento perceptual puede guiar la cuantificación.

### Imágenes I, P y B

En el grupo de imágenes (GOP) ilustrativo **I₀ B₁ B₂ P₃**, I₀ se codifica sin otras imágenes. P₃ puede predecirse desde I₀ mediante vectores de movimiento y un residuo. En MPEG-2, B₁ y B₂ pueden combinar ambas referencias, por lo que P₃ se decodifica antes de mostrar B₁. Las B convencionales de MPEG-2 no sirven de referencia. AVC permite que algunas B sí lo hagan.

## English

[Overview](../README.en.md)

### Spatial and temporal compression

Question 4 (p. 8) compares source signals with compressed streams. The HD-SDI line rate includes interface framing as well as active pixels.

| Signal | Uncompressed reference | Compressed example |
| --- | --- | --- |
| 8-bit SD | 216 Mbit/s | MPEG-2 at 2–7 Mbit/s |
| HD 1080i, HD-SDI | 1.485 Gbit/s | MPEG-2 ≈ 20 Mbit/s |
| HD 1080i, HD-SDI | 1.485 Gbit/s | AVC ≈ 10 Mbit/s |
| Stereo PCM, 48 kHz, 16 bits | 1.536 Mbit/s | ≈ 192 kbit/s |

**Review of the original table.** The report prints “4:4:2”. We interpret this as 4:2:2 because BT.601 sampling gives (13.5 + 6.75 + 6.75) × 8 = 216 Mbit/s. For PCM, 48 000 × 16 × 2 = 1 536 000 bit/s. Compressed rates are illustrative.

Lossless coding recovers samples exactly. In a lossy encoder, the discrete cosine transform (DCT) concentrates energy into a few coefficients in smooth regions. Quantisation reduces precision and entropy coding assigns fewer bits to frequent symbols. Perceptual masking can guide audio quantisation.

### I, P and B pictures

In the illustrative group of pictures (GOP) **I₀ B₁ B₂ P₃**, I₀ requires no other picture. P₃ can be predicted from I₀ using motion vectors and a residual. In MPEG-2, B₁ and B₂ can combine both references, so P₃ is decoded before B₁ is displayed. Conventional MPEG-2 B pictures cannot serve as references. AVC allows some B pictures to do so.
