## Contexto y declaración del problema
En el diseño anterior del proyecto había tres interfaces de repositorio separadas para los tres estados diferentes que existían en el sistema. Esto resultaba en una duplicación de código innecesaria. Además, no había una clase de dominio que unificara los tres estados en una sola entidad, lo que dificultaba el manejo de los mismos en el código.

## Opciones consideradas
- Mantener las tres interfaces de repositorio separadas.
- Crear una única interfaz de repositorio para unificar los tres estados en una sola entidad.
- Crear una clase de dominio "Estado" que unifique los tres estados en una sola entidad y eliminar las interfaces de repositorio separadas.
- Crear una interfaz para los estados para tener un mayor control sobre su uso en el código.

## Decisión tomada
Decidimos crear una clase de dominio "Estado" que unifique los tres estados diferentes en una sola entidad y eliminar las interfaces de repositorio separadas. No se consideró necesario crear una interfaz para los estados debido a que su naturaleza es demasiado simple y solo añadiría más complejidad al uso de los estados.


## Argumentos
- La creación de una clase de dominio "Estado" es una solución más sencilla y efectiva que mantener las tres interfaces de repositorio separadas. Además, la eliminación de las interfaces de repositorio separadas reduce la duplicación de código y simplifica el manejo de los estados en el código.

- La creación de una interfaz para los estados se consideró innecesaria debido a la simplicidad de los estados y el poco valor que agregaría al uso de los mismos en el código.