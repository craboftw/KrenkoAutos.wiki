## Contexto y declaración del problema
Para el hito 3 del proyecto es necesario que las clases de dominio estén bien definidas y estructuradas para evitar errores y facilitar su implementación. Además, se quiere tener un código más limpio y reducir la cantidad de código redundante. 

## Opciones consideradas
- No usar Lombok y escribir manualmente los getters y setters, el constructor, y otros métodos.
- Usar Lombok con anotaciones específicas para cada método (por ejemplo, @Getter, @Setter, @NoArgsConstructor, etc.).
- Usar Lombok con la anotación @Data, que incluye todos los métodos anteriores.

## Decisión tomada
Hemos decidido utilizar la anotación @Data de Lombok para las clases de dominio. 

## Argumentos 
- Reduce el código redundante y mejora la legibilidad del código al generar automáticamente los métodos getter, setter, equals, hashcode, y toString.
- Prepara las clases de dominio para el hito 3 al hacer que sean más fáciles de leer y mantener.
- Reduce la probabilidad de errores humanos al evitar errores de tipeo al definir manualmente los métodos. 