## Contexto y declaración del problema

En una decisión anterior se estableció la identificación por defecto de los clientes y las autocaravanas en el sistema mediante el DNI y la matrícula, respectivamente. Sin embargo, debido a la necesidad de introducir los datos de manera más sencilla, se ha decidido cambiar a la identificación mediante un identificador único (id). Esto ha llevado a la necesidad de modificar los servicios para que sigan funcionando con DNI y matrícula, además de con el nuevo identificador.

## Opciones consideradas

- Mantener la identificación por defecto de los clientes y las autocaravanas mediante DNI y matrícula.
- Cambiar la identificación por defecto a un identificador único.

## Decisión tomada

Se ha decidido cambiar la identificación por defecto de los clientes y las autocaravanas a un identificador único.

## Argumentos

- La identificación mediante un identificador único permite una fácil identificación y búsqueda de clientes y autocaravanas en el sistema.
- La introducción de los datos se hace más sencilla al no tener que introducir el DNI o la matrícula en cada registro.
- Se ha implementado la sobrecarga de los servicios para que funcionen tanto con el nuevo identificador como con el DNI y la matrícula, lo que permite una transición suave hacia el nuevo sistema de identificación.
- El cambio permite una mayor flexibilidad en caso de que se desee modificar la forma en que se identifican los clientes y las autocaravanas en el futuro.