# Experimental validation

With the system powered down, the multimeter read **30.2 Ω** against **30 Ω** calculated. With one, two, three and four modules the measured differential swing was **5.36 / 4.84 / 4.32 / 3.96 Vpp**, respectively (Table 11).

![Multimeter connected to the prototype](../assets/measurements/load.webp)

Team photograph, Figure 43, p. 49.

| External bias per leg | Calculated idle voltage | Measured idle voltage |
|---|---:|---:|
| 220 Ω | 332.3 mV | 320 mV |
| 270 Ω | 276.6 mV | 240 mV |
| 470 Ω | 168.7 mV | 160 mV |

Table 13 shows that only 220 Ω exceeded the 250 mV target on the bench. Rising/falling transition times were 5.20/6.40 ns. Settling times were 86.40/110.40 ns within ±140 mV (Table 15).

| Quantity | Nominal | Measured |
|---|---:|---:|
| UART bit | 8.68 µs | 8.56 µs |
| Master / slave DE | 540.83 µs each | 584 / 568 µs |
| Transaction | 1.182 ms | 1.361 ms differential / 1.368 ms from DE |

![Scope capture of request and reply on the bus](../assets/measurements/transaction.webp)

Figure 70, p. 67. The cursors delimit slave activity. The measured differential intervals sum to 583 + 212 + 566 = 1361 µs (Table 16).

![Enable signals of both drivers](../assets/measurements/enable.webp)

Figure 73, p. 69. The master released its driver 216 µs before the slave enabled its driver. The DE pulses did not overlap in the observed transaction.

[ES](./experimental-validation.md) · [EN](./experimental-validation.en.md)
