# ADR: Utilizar el patrón de diseño Strategy para mejorar el diseño del proyecto

## Contexto y declaración del problema

En el diseño inicial del proyecto, solo sabíamos C++ y por lo tanto, se pensó en una implementación que permitiera al cliente agregar sus propias reglas de negocio a través de una lista de funciones. Sin embargo, al implementar en Java, se encontró que esta solución no era adecuada para este lenguaje.

## Opciones consideradas

- Continuar con la implementación de la lista de funciones para implementar las reglas de negocio.
- Utilizar el patrón de diseño Strategy para definir diferentes estrategias de negocio.

## Decisión tomada

Optamos por utilizar el patrón de diseño Strategy para lograr un mejor diseño.

## Argumentos

- El uso del patrón de diseño Strategy permite definir diferentes estrategias de negocio, lo que facilita la implementación de nuevas reglas de negocio en el futuro.
- El profesor recomendó el uso del patrón de diseño Strategy, lo que indica que es una solución bien establecida en el ámbito de la programación.
- Se eliminó la lista de funciones, lo que simplifica el diseño y lo hace más fácil de mantener.
- Se agregaron varias interfaces para seguir el Patrón Respository, lo que ayuda a mantener la consistencia en el código.
- Las clases ServicioReserva, ServicioAutocaravana y ServicioCliente implementan las interfaces y definen los métodos, lo que permite al cliente definir las reglas de negocio y cómo se almacenan.