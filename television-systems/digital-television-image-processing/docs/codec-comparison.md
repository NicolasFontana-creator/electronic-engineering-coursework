[Resumen](../README.md) · [English](#english)

# MPEG-2 Video frente a H.264/AVC

| Herramienta | MPEG-2 Video | H.264/AVC |
| --- | --- | --- |
| Transformación | DCT 8 × 8 | Entera 4 × 4 y, según perfil, 8 × 8 |
| Movimiento | Predicción por bloques, medio píxel | Particiones variables, cuarto de píxel en luma |
| Referencias | Imágenes I y P | Múltiples referencias y predicción intra direccional |
| Entropía | VLC | CAVLC o CABAC según perfil |
| Desbloqueo | Sin filtro normativo en el bucle | Filtro dentro del bucle de reconstrucción |
| Complejidad y eficiencia | Menor complejidad típica, mayor tasa a calidad comparable | Más decisiones de codificación, generalmente menor tasa |

En el ejemplo HD de la consigna 7, pasar de 20 a 10 Mbit/s libera 10 Mbit/s para otros servicios. El ahorro depende de la escena, del codificador y del criterio de calidad.

En ISDB-Tb argentino, H.264/AVC codifica video. MPEG-2 Transport Stream multiplexa paquetes de video, audio y datos antes de la codificación de canal y modulación. Usar ese transporte no obliga a codificar las imágenes con MPEG-2 Video.

## English

[Overview](../README.en.md)

### MPEG-2 Video versus H.264/AVC

| Tool | MPEG-2 Video | H.264/AVC |
| --- | --- | --- |
| Transform | 8 × 8 DCT | 4 × 4 integer transform and profile-dependent 8 × 8 |
| Motion | Block prediction, half-pixel precision | Variable partitions, quarter-pixel luma precision |
| References | I and P pictures | Multiple references and directional intra prediction |
| Entropy coding | VLC | CAVLC or CABAC depending on profile |
| Deblocking | No normative in-loop filter | In-loop deblocking filter |
| Complexity and efficiency | Typically simpler, higher rate at comparable quality | More encoding decisions, typically lower rate |

In the HD example from question 7, reducing the rate from 20 to 10 Mbit/s frees 10 Mbit/s for other services. Savings depend on the scene, encoder and quality criterion.

In Argentina’s ISDB-Tb system, H.264/AVC encodes video. MPEG-2 Transport Stream multiplexes video, audio and data packets before channel coding and modulation. That transport format does not require MPEG-2 Video encoding.
