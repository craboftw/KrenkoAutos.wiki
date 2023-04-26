## Contexto y declaración del problema

En el diseño actual del proyecto, los repositorios son responsables de buscar y comprobar si existen los objetos y estados en el sistema. Sin embargo, se ha detectado que esto puede llevar a una sobrecarga de responsabilidades en los repositorios.

## Opciones consideradas

- Mantener la responsabilidad actual de los repositorios de buscar y comprobar la existencia de objetos y estados en el sistema.
- Cambiar la responsabilidad de buscar y comprobar la existencia de objetos y estados a los servicios, y limitar a los repositorios a cargar y guardar datos solamente.

## Decisión tomada

Se ha decidido cambiar la responsabilidad de buscar y comprobar la existencia de objetos y estados a los servicios, y limitar a los repositorios a cargar y guardar datos solamente.

## Argumentos

- Los servicios son los responsables de manejar las acciones en el sistema, por lo que es lógico que sean ellos quienes verifiquen si existen los objetos y estados necesarios para llevar a cabo las acciones correspondientes.
- Limitar a los repositorios a cargar y guardar datos solamente simplifica su implementación y reduce su complejidad. Además, esto hace que sea más fácil mantener el código y evitar errores en el futuro.
- El cambio en la responsabilidad aumenta la cohesión en el código, ya que cada componente se centra en una única tarea específica.