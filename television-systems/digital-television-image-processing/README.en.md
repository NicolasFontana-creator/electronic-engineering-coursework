# Digital Television: Image Processing and Video Compression

[Español](README.md) · [English](README.en.md)

**Nicolás Nahuel Fontana** · Television Systems · Assignment 7 · 2026

Electronic Engineering · Universidad Tecnológica Nacional, Facultad Regional Paraná · Instructor Ing. Carlos Granero.

How much data does it take to transmit a colour image? This literature study follows the signal from capture to transport to identify which information is retained, estimated or discarded. Rates are classroom examples. No equipment tests were performed for this study.

## Study guide

- [From analogue signals to a digital multiplex](docs/analog-vs-digital.md#english)
- [From photons to RGB values](docs/image-acquisition.md#english)
- [Luma and chroma subsampling](docs/chroma-subsampling.md#english)
- [Spatial and temporal compression](docs/video-compression.md#english)
- [MPEG-2 Video versus H.264/AVC](docs/codec-comparison.md#english)

![Sample counts by component over four columns and two rows. All formats retain eight luma samples](assets/figures/chroma.svg)

*Original count diagram. Dot positions do not specify chroma siting.*

| Format | Y′ + Cb + Cr over 4 × 2 | Bits per pixel at 8 bits per sample |
| --- | --- | --- |
| 4:4:4 | 8 + 8 + 8 | 24 |
| 4:2:2 | 8 + 4 + 4 | 16 |
| 4:2:0 | 8 + 2 + 2 | 12 |

4:2:2 halves horizontal colour resolution. 4:2:0 also halves vertical colour resolution. Prefiltering limits aliasing. This sampling choice precedes encoding and exploits reduced sensitivity to colour detail, although coloured edges and captions can suffer.

## Conclusions

Moving from 4:4:4 to 4:2:0 halves the sample count in this example at the expense of colour detail. Temporal prediction saves bits by describing changes between pictures. Separating these mechanisms helps assess picture quality and multiplex capacity independently.

## References

- Nicolás Nahuel Fontana (2026). *TP N.º 7 – Televisión Digital*. UTN-FRP, pp. 2–11. *Clase Televisión Digital – parte 1* · *Compresión de video para la televisión*.
- [Basler · YUV](https://www.baslerweb.com/en-in/learning/yuv-color-coding/) · [Hamamatsu · CCD, EM-CCD & CMOS](https://camera.hamamatsu.com/eu/en/learn/technical_information/thechnical_guide/visual_guide.html) · [Teledyne · CCD vs CMOS](https://www.teledynevisionsolutions.com/learn/learning-center/imaging-fundamentals/ccd-vs-cmos/).
- [ITU-R BT.601](https://www.itu.int/rec/R-REC-BT.601) · [ITU-T H.222.0](https://www.itu.int/rec/T-REC-H.222.0) · [ITU-T H.262](https://www.itu.int/rec/T-REC-H.262) · [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264).
- [Argentina · Resolución 7/2013, anexos I y II](https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-7-2013-218527).
