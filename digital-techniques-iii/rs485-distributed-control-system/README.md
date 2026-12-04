# Sistema Distribuido de Control mediante RS-485 y ESP32

[Español](README.md) · [English](README.en.md)

Trabajo práctico n.º 10 · Técnicas Digitales III · Ingeniería Electrónica · UTN Facultad Regional Paraná · 2026.

Nicolás Fontana · Nicolás Molo · Malena Silvestre

Un ESP32 maestro consulta tres ESP32 esclavos sobre el par diferencial A/B. S1 integra lector RFID, contacto magnético, servomotor y LED para el acceso. S2 regula el ambiente con DHT11, ventilador y buzzer. S3 mide con INA219 y administra el relé y la iluminación.

El maestro presenta los estados en un LCD 1602A por I²C, sirve una interfaz web por Wi-Fi y brinda supervisión remota con Ubidots mediante MQTT. El ciclo local de consultas continúa independientemente de Internet.

![Los cuatro ESP32 del prototipo cableado](assets/measurements/prototype.webp)

Fotografía del equipo. Ilustración 24, p. 30.

## Mi contribución al proyecto

Mi responsabilidad principal (Nicolás Fontana) fue diseñar el bus y desarrollar el firmware de comunicaciones. Caractericé los módulos, dimensioné la carga y la polarización, y analicé la geometría, las reflexiones y el establecimiento de la señal. En firmware trabajé sobre el direccionamiento, las funciones P6, CRC-8, polling y la temporización de UART y DE. Las aplicaciones de los tres nodos y la integración del sistema corresponden al trabajo conjunto.

## Documentación técnica

- [Diseño eléctrico del bus](docs/bus-design.md)
- [Firmware y acceso al medio](docs/firmware-architecture.md)
- [Protocolo P6 y temporización UART](docs/communication-protocol.md)
- [Validación experimental](docs/experimental-validation.md)

Las mediciones respaldan el intercambio ordenado y el margen de reposo del prototipo de 40 cm. El modelo nominal subestima la duración de la transacción real. La carga de 30 Ω responde a las terminaciones instaladas en estos cuatro módulos; extender el cableado o cambiar el número de nodos requiere revisar carga, polarización y reflexiones. Los archivos originales del firmware no acompañan al informe.
