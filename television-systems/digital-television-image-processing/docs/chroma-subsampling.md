[Resumen](../README.md) · [English](#english)

# Luma y submuestreo de crominancia

La consigna 2 (p. 4) emplea este modelo YUV, con la notación original.

- Y = 0,299R + 0,587G + 0,114B
- U = 0,493(B − Y)
- V = 0,877(R − Y)

Los pesos suman 1. Para R = G = B, ambas diferencias se anulan. En video con componentes no lineales se habla de luma Y′. El formato digital Y′CbCr utiliza escalas y niveles de referencia definidos por la norma. Los valores U y V del modelo analógico no se copian directamente como códigos Cb y Cr. El redondeo puede introducir error incluso en 4:4:4.

![Muestras por componente en cuatro columnas y dos filas. La luma mantiene ocho muestras en los tres formatos](../assets/figures/chroma.svg)

*Diagrama propio de recuentos, sin fijar la posición de fase de la crominancia.*

| Formato | Y′ + Cb + Cr en 4 × 2 | Bits por píxel a 8 bits por muestra |
| --- | --- | --- |
| 4:4:4 | 8 + 8 + 8 | 24 |
| 4:2:2 | 8 + 4 + 4 | 16 |
| 4:2:0 | 8 + 2 + 2 | 12 |

En 4:2:2 se reduce a la mitad la resolución horizontal del color. En 4:2:0 también se reduce la vertical. El filtrado previo limita el aliasing. El ahorro aprovecha la menor sensibilidad al detalle cromático, pero puede afectar bordes de color y rótulos. Es una decisión de muestreo anterior a la codificación.

## English

[Overview](../README.en.md)

### Luma and chroma subsampling

Question 2 (p. 4) uses the following YUV model in the original notation.

- Y = 0.299R + 0.587G + 0.114B
- U = 0.493(B − Y)
- V = 0.877(R − Y)

The weights sum to 1. When R = G = B, both differences vanish. Nonlinear video components yield luma Y′. Digital Y′CbCr uses standard-specific scaling and reference levels. Analogue U and V values cannot simply be copied into Cb and Cr codes. Rounding can introduce errors even at 4:4:4.

![Sample counts by component over four columns and two rows. All formats retain eight luma samples](../assets/figures/chroma.svg)

*Original count diagram. Dot positions do not specify chroma siting.*

| Format | Y′ + Cb + Cr over 4 × 2 | Bits per pixel at 8 bits per sample |
| --- | --- | --- |
| 4:4:4 | 8 + 8 + 8 | 24 |
| 4:2:2 | 8 + 4 + 4 | 16 |
| 4:2:0 | 8 + 2 + 2 | 12 |

4:2:2 halves horizontal colour resolution. 4:2:0 also halves vertical colour resolution. Prefiltering limits aliasing. This sampling choice precedes encoding and exploits reduced sensitivity to colour detail, although coloured edges and captions can suffer.
