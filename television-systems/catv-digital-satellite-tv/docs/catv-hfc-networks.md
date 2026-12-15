# Arquitectura y Funcionamiento de Redes CATV/HFC

La cabecera recibe contenidos satelitales, terrestres y locales. Codifica el audio y el video, reúne programas en un flujo MPEG-TS y modula portadoras QAM. En una red HFC convencional, la fibra transporta las señales hasta un nodo óptico. Allí se recupera la señal de radiofrecuencia (RF) que alimenta las ramas coaxiales.

![Combinación de televisión y datos antes del transporte óptico y la distribución coaxial](../assets/diagrams/hfc.webp)

*Combinación de televisión y datos antes del transporte óptico y la distribución coaxial · Nicolás Nahuel Fontana, TFI 2026, il. 1, p. 2.*

El cable módem intercambia tráfico IP con el CMTS mediante DOCSIS. El video distribuido directamente por QAM puede compartir coaxial con esos datos. En Remote PHY, el núcleo conserva el control de acceso al medio y el nodo remoto genera la RF.

### Del transporte al abonado

Un anillo de fibra puede conectar cabecera y centros de distribución. La planta coaxial se ramifica. Los amplificadores compensan pérdidas y la ecualización corrige la pendiente de atenuación con la frecuencia. Un splitter reparte potencia entre ramas. Un tap deriva una fracción hacia las acometidas y conserva una salida de paso. En el domicilio, el decodificador sintoniza, demodula y selecciona el programa. Cuando hay acceso condicional se requiere autorización.

### Dos servicios sobre la misma planta

El CMTS coordina el acceso de los módems al canal de retorno. El video entregado como tráfico IP consume recursos DOCSIS, a diferencia de una portadora de televisión digital convencional con su propio múltiplex.

| Generación | Cambio analizado en el informe |
|---|---|
| DOCSIS 3.0 | Agrupación de canales de subida y bajada y soporte de IPv6. |
| DOCSIS 3.1 | OFDM descendente, OFDMA ascendente y codificación LDPC. |
| DOCSIS 4.0 | ESD amplía el espectro hasta 1,8 GHz. FDX permite reutilizar parte del espectro en ambos sentidos mediante coordinación y cancelación de interferencias. |

### Acceso distribuido

El transporte Ethernet/IP sobre fibra enlaza el CCAP Core con el dispositivo Remote PHY (RPD). En Remote MAC-PHY también se desplaza el control de acceso al medio. Las alternativas requieren compatibilidad entre cabecera, planta y módems. El relevamiento visual no identifica la versión DOCSIS del operador.

![Funciones MAC y PHY en HFC convencional y Remote PHY](../assets/diagrams/remote-phy.webp)

*Funciones MAC y PHY en HFC convencional y Remote PHY · Nicolás Nahuel Fontana, TFI 2026, il. 10, p. 11.*

Fuente · Nicolás Nahuel Fontana, TFI Sistemas de Televisión, UTN-FRP, 2026, pp. 2–12. [Volver al índice](../README.md)
