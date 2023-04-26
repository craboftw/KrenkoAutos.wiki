
## Contexto y declaración del problema

En una decisión anterior, se había decidido cambiar la responsabilidad de buscar y comprobar la existencia de objetos y estados a los servicios, y limitar a los repositorios a cargar y guardar datos solamente. Sin embargo, después de consultar con el profesor, se ha recomendado revertir esta decisión.

## Opciones consideradas

- Mantener la responsabilidad actual de los repositorios de buscar y comprobar la existencia de objetos y estados en el sistema.
- Cambiar la responsabilidad de buscar y comprobar la existencia de objetos y estados a los servicios, y limitar a los repositorios a cargar y guardar datos solamente (decisión anterior).

## Decisión tomada

Se ha decidido revertir la decisión anterior y mantener la responsabilidad actual de los repositorios de buscar y comprobar la existencia de objetos y estados en el sistema.

## Argumentos

- Después de consultar con el profesor, se ha concluido que es más adecuado que los repositorios sigan siendo responsables de buscar y comprobar la existencia de objetos y estados en el sistema, ya que esto es parte de su función principal.
- Esta decisión también ayuda a mantener la cohesión en el código, ya que cada componente se centra en una tarea específica y no hay solapamiento de responsabilidades entre los servicios y los repositorios.