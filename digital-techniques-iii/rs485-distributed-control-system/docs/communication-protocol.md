# Protocolo P6 y temporización UART

![Orden de los seis campos P6](../assets/diagrams/frame-es.svg)

Estructura conceptual de la trama. Fuente: tablas 7–10, pp. 33–36.

START = 0xAA y END = 0x55 delimitan la trama. ADDR contiene origen en el nibble alto y destino en el bajo. El maestro usa 0, S1–S3 usan 1–3 y 0xF identifica difusión. FUNCTION selecciona la operación y DATA contiene un valor, orden o máscara. La respuesta normal activa el bit 7 de FUNCTION; 0x7F señala error.

Por ejemplo, la consulta 0x30 de tensión en S3 obtiene la respuesta 0xB0. ADDR cambia de 0x03 a 0x30 al invertirse origen y destino. CRC-8 cubre ADDR, FUNCTION y DATA con el polinomio x⁸ + x² + x + 1 (0x07). Una discrepancia al recalcularlo invalida la trama.

A 115200 baudios en 8N1, cada octeto ocupa diez tiempos de bit. Seis octetos requieren 60/115200 s = 520,83 µs. Las guardas de 10 µs antes y después elevan la habilitación nominal a 540,83 µs. Con un retorno configurado de 100 µs, el modelo simplificado de dos transmisiones da 1,182 ms (pp. 36–39).

[ES](./communication-protocol.md) · [EN](./communication-protocol.en.md)
