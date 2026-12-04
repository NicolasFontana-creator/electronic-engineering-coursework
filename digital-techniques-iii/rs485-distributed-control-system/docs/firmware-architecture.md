# Firmware y acceso al medio

El maestro inicia cada intercambio. Los esclavos escuchan con el driver deshabilitado. Una lectura RFID válida, por ejemplo, queda registrada en una bandera hasta que S1 recibe su consulta. S1 devuelve la máscara de estado; el maestro decide la acción siguiente. Sólo el destinatario de la consulta ocupa el bus durante la respuesta.

![Secuencia consulta, liberación y respuesta](../assets/diagrams/polling-es.svg)

Diagrama conceptual basado en §2.4.1, pp. 30–32.

Una señal común controla DE y /RE. Al transmitir se habilita el driver, se respeta la guarda previa, se emiten los seis bytes y, después del último bit de parada y de la guarda posterior, se retorna a recepción. La espera de retorno del esclavo evita ocupar el par durante el cambio de sentido.

[ES](./firmware-architecture.md) · [EN](./firmware-architecture.en.md)
