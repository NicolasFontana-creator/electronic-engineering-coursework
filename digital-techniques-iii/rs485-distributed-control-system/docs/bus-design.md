# Diseño eléctrico del bus

La señalización diferencial y los transmisores de alta impedancia al deshabilitarse permiten compartir un par UTP entre cuatro nodos. El MAX485 alimentado a 5 V conecta la UART de cada ESP32 al par. El informe contempla adaptación de nivel en la salida RO hacia el ESP32 de 3,3 V y masa común.

El troncal lineal mide 40 cm, con separación nominal de 13,33 cm y derivaciones externas de 3 cm. Cada módulo comercial incorpora 120 Ω entre A y B y dos resistencias de polarización de 20 kΩ. Las cuatro terminaciones en paralelo dan **30 Ω**. Esta carga es más exigente que los 54 Ω del ensayo de referencia del transceptor.

Con UTP de 100 Ω y 120 Ω al extremo, Γ = (120 − 100)/(120 + 100) ≈ +0,091. En un nodo intermedio, el modelo idealizado da |Γ| ≈ 0,294. Para un factor de velocidad de 0,66 el recorrido de ida y vuelta del troncal es de 4,04 ns. Los flancos rápidos justifican contrastar el modelo con el osciloscopio.

En reposo, cada rama interna equivale a 5 kΩ. Con alimentación de 5 V, el divisor simétrico da 5 × 30/(5000 + 30 + 5000) ≈ 15 mV. Para superar el umbral de 200 mV con 50 mV adicionales se agregó un pull-up en A y un pull-down en B. La selección preliminar de 270 Ω se contrastó con 220 y 470 Ω en banco. Fuente: §2.1, pp. 5–13.

[ES](./bus-design.md) · [EN](./bus-design.en.md)
