# Distributed Control System Using RS-485 and ESP32

[Español](README.md) · [English](README.en.md)

Practical assignment 10 · Digital Techniques III · Electronic Engineering · UTN Facultad Regional Paraná · 2026.

Nicolás Fontana · Nicolás Molo · Malena Silvestre

One master ESP32 polls three slave ESP32s on the A/B differential pair. S1 combines RFID, a magnetic door contact, a servo and LEDs for access control. S2 uses a DHT11, a fan and a buzzer for environmental control. S3 measures with an INA219 and manages a relay and lighting.

The master presents status on an I²C 1602A LCD, serves a local web interface over Wi-Fi and provides remote supervision through Ubidots over MQTT. Local polling runs independently of Internet connectivity.

![Four interconnected ESP32 prototype boards](assets/measurements/prototype.webp)

Team photograph. Figure 24, p. 30.

## My Contributions

My main responsibility (Nicolás Fontana) was bus design and communications firmware. I characterized the modules, sized the load and bias network, and analysed bus geometry, reflections and signal settling. My firmware work covered addressing, P6 functions, CRC-8, polling, UART timing and DE control. The three node applications and system integration were team efforts.

## Technical documentation

- [Electrical bus design](docs/bus-design.en.md)
- [Firmware and medium access](docs/firmware-architecture.en.md)
- [P6 protocol and UART timing](docs/communication-protocol.en.md)
- [Experimental validation](docs/experimental-validation.en.md)

Measurements support orderly exchange and adequate idle margin on the 40 cm prototype. The nominal model underestimates actual transaction duration. The 30 Ω load results from the terminations fitted to these four modules. A longer cable or different node count requires reassessment of loading, bias and reflections. Original firmware files did not accompany the report.
