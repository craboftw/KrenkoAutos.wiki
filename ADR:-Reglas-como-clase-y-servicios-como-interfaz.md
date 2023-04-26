## Contexto y declaración del problema
Inicialmente, el proyecto tenía una estructura de implementación
directa para los servicios con una interfaz de reglas que 
contenía una lista de funciones para implementar las reglas 
de negocio. Sin embargo, vimos que esta implementación
no era escalable y mantenible a largo plazo, y que no permitía
la separación de responsabilidades de manera adecuada.

## Opciones consideradas
- Implementación directa de servicios con interfaz de reglas.
- Implementación de reglas como clase y servicios como interfaz.

## Decisión tomada

Se ha optado por implementar las reglas como una clase y los 
servicios como una interfaz.

## Argumentos

- Permite una mejor separación de responsabilidades, lo que hace que el código sea más fácil de entender y mantener.
- Proporciona una mayor modularidad, lo que permite agregar o eliminar reglas sin afectar a otras partes del sistema.
- Mejora la escalabilidad del sistema, ya que cada clase de reglas puede contener múltiples funciones relacionadas con la regla.
- Hace que el código sea más fácil de probar, ya que las reglas se pueden probar por separado.

