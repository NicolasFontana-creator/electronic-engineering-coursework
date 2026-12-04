# Firmware and medium access

The master initiates each exchange. Slaves listen with their drivers disabled. A valid RFID read, for example, sets a local flag until S1 is polled. S1 returns its status mask and the master selects the next action. Only the addressed slave drives the bus during the reply.

![Request, release and response sequence](../assets/diagrams/polling-en.svg)

Conceptual sequence after §2.4.1, pp. 30–32.

One signal controls DE and /RE. A transmitter enables its driver, observes the leading guard, sends six bytes and returns to receive mode after the last stop bit and trailing guard. The slave turnaround delay leaves the pair free during the direction change.

[ES](./firmware-architecture.md) · [EN](./firmware-architecture.en.md)
