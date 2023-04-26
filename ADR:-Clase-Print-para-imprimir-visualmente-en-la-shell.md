## Contexto y declaración del problema

En el diseño inicial del proyecto, cada clase de dominio debía implementar su propio método to_string() para poder mostrar información en la terminal. Sin embargo, esto generaba cierta redundancia de código y no permitía una visualización coherente de la información en la shell. Se requiere una decisión sobre cómo resolver este problema.

## Opciones consideradas

- Continuar con la implementación actual, en la que cada clase de dominio tiene su propio método to_string().
- Crear una clase Print que implemente métodos para imprimir de manera visual y colorida en la shell, y hacer que cada clase de dominio llame a estos métodos para mostrar su información.

## Decisión tomada

Se ha decidido crear una clase Print que implemente métodos para imprimir de manera visual y colorida en la shell, y hacer que cada clase de dominio llame a estos métodos para mostrar su información.

## Argumentos

- La implementación actual puede generar redundancia de código y dificultar la visualización coherente de la información en la shell.
- La creación de una clase Print permitirá una visualización coherente y colorida de la información en la shell, lo que puede hacer que sea más fácil de entender y seguir para los usuarios.
- Además, esta solución permitirá una mayor flexibilidad en la personalización de la visualización de la información en la shell.