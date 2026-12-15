# Arquitectura de Transmisión de Televisión Digital Terrestre ISDB-Tb

La cadena combina video H.264/AVC y audio AAC/HE-AAC en un MPEG-2 TS con paquetes de 188 bytes. El adaptador genera un BTS de 204 bytes por paquete para organizar la transmisión jerárquica. La codificación Reed–Solomon y convolucional, junto con el entrelazado, protege los datos frente a errores.

![Cadena ISDB-Tb desde las fuentes de audio y video hasta el receptor UHF](../assets/diagrams/isdb.webp)

*Cadena ISDB-Tb desde las fuentes de audio y video hasta el receptor UHF · Nicolás Nahuel Fontana, TFI 2026, il. 28, p. 29.*

BST-OFDM organiza 13 segmentos dentro del canal de 6 MHz. El ejemplo reserva el central para One-Seg. El informe estudia el codificador Ateme KYRION CM5000e, el adaptador ENENSYS SmartGate ISDB y el transmisor UHF Rohde & Schwarz TMU9compact como referencias de cada etapa.

![Ejemplo de recepción parcial en el segmento central y recepción de los trece segmentos](../assets/diagrams/segments.webp)

*Ejemplo de recepción parcial en el segmento central y recepción de los trece segmentos · Nicolás Nahuel Fontana, TFI 2026, il. 34, p. 34.*

### Del múltiplex al excitador

El adaptador incorpora información de organización y señalización. El TFI indica una tasa BTS constante de aproximadamente 32,508 Mbit/s. Conviene distinguir la adaptación BTS de la posterior protección Reed–Solomon RS(204,188), aunque en ambas descripciones aparezca la misma longitud de paquete.

El excitador puede asignar los segmentos a un máximo de tres capas jerárquicas (A, B y C) con parámetros diferenciados. El entrelazado temporal y frecuencial distribuye errores concentrados. La IFFT forma el símbolo OFDM y el prefijo cíclico proporciona un intervalo de guarda frente a réplicas retardadas.

### Radiación y recepción

Tras la excitación, el amplificador de potencia y el filtro de salida alimentan la antena de UHF. El receptor doméstico demodula, corrige errores, recupera el TS y selecciona un programa. El número de programas no viene determinado por el número de segmentos.

El marco argentino citado por el informe para el SATVD-T comprende el Decreto 1148/2009 y la Resolución 7/2013 de la Secretaría de Comunicaciones, incluidos sus anexos. La ilustración 37 distingue la canalización de 2013 de la asignación de 2014. Este resumen conserva el contexto histórico del trabajo.

![Multiplexación de programas y adaptación de TS a BTS](../assets/diagrams/bts.webp)

*Multiplexación de programas y adaptación de TS a BTS · Nicolás Nahuel Fontana, TFI 2026, il. 30, p. 31.*

![Protección de canal y formación de la señal OFDM en el excitador](../assets/diagrams/ofdm.webp)

*Protección de canal y formación de la señal OFDM en el excitador · Nicolás Nahuel Fontana, TFI 2026, il. 31, p. 32.*

Fuente · Nicolás Nahuel Fontana, TFI Sistemas de Televisión, UTN-FRP, 2026, pp. 28–35. [Volver al índice](../README.md)
