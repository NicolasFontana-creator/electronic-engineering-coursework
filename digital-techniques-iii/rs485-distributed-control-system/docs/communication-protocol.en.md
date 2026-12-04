# P6 protocol and UART timing

![Order of the six P6 fields](../assets/diagrams/frame-en.svg)

Conceptual frame layout. Source: Tables 7–10, pp. 33–36.

START = 0xAA and END = 0x55 delimit the frame. ADDR encodes the source in its high nibble and the destination in its low nibble. The master uses 0, S1–S3 use 1–3 and 0xF identifies broadcast. FUNCTION selects an operation and DATA holds a value, command or bit mask. A normal reply sets bit 7 of FUNCTION; 0x7F signals an error.

For example, S3 voltage query 0x30 receives reply 0xB0. ADDR changes from 0x03 to 0x30 when source and destination swap. CRC-8 covers ADDR, FUNCTION and DATA using x⁸ + x² + x + 1 (0x07). A mismatch on recomputation invalidates the frame.

At 115200 baud with 8N1 framing, each octet occupies ten bit periods. Six octets require 60/115200 s = 520.83 µs. Leading and trailing 10 µs guards bring nominal driver enable time to 540.83 µs. With a configured 100 µs turnaround, the simplified two-transmission model gives 1.182 ms (pp. 36–39).

[ES](./communication-protocol.md) · [EN](./communication-protocol.en.md)
