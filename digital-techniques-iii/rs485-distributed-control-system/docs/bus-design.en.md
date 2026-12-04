# Electrical bus design

Differential signalling and high-impedance disabled drivers let four nodes share one UTP pair. A 5 V MAX485 connects each ESP32 UART to the pair. The report specifies level adaptation from RO to the 3.3 V ESP32 input and a common reference.

The linear trunk is 40 cm long with nominal 13.33 cm node spacing and 3 cm external stubs. Each commercial module has 120 Ω across A/B and two 20 kΩ bias resistors. Four parallel terminations give **30 Ω**, a heavier load than the 54 Ω transceiver reference test.

For 100 Ω UTP and a 120 Ω end load, Γ = (120 − 100)/(120 + 100) ≈ +0.091. At an intermediate node the idealized model gives |Γ| ≈ 0.294. With a velocity factor of 0.66 the trunk round-trip delay is 4.04 ns. Fast edges make an oscilloscope check of settling important.

At idle each internal bias leg is equivalent to 5 kΩ. With a 5 V supply the symmetric divider gives 5 × 30/(5000 + 30 + 5000) ≈ 15 mV. An external pull-up on A and pull-down on B targeted 50 mV above the 200 mV threshold. The initial 270 Ω choice was tested alongside 220 and 470 Ω. Source: §2.1, pp. 5–13.

[ES](./bus-design.md) · [EN](./bus-design.en.md)
