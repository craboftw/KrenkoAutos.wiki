# ADR: Interfaces de repositorio separadas para objetos y sus estados

## Contexto y declaración del problema

Se ha observado que los objetos y sus estados comparten una misma interfaz de repositorio en el proyecto actual.

## Opciones consideradas

- Mantener la interfaz de repositorio actual para objetos y estados.
- Separar las interfaces de repositorio para objetos y estados.

## Decisión tomada

Se ha decidido separar las interfaces de repositorio para objetos y estados.

## Argumentos
Hemos decidido separar las interfaces de repositorio para objetos y estados porque:

- Permite una mayor flexibilidad en la implementación, ya que los objetos y sus estados tienen diferentes requisitos de almacenamiento y recuperación.
- Simplifica el diseño y lo hace más fácil de entender y mantener.
- Facilita la implementación de nuevas funcionalidades en el futuro.
- Permite una mayor cohesión en el código y ayuda a mantener la consistencia en el proyecto.