## Contexto y declaración del problema
El servicio actual utiliza objetos de tipo LocalDate para manejar fechas. Sin embargo, al utilizar la biblioteca Jackson para la serialización y deserialización de objetos, se ha encontrado que LocalDate no es compatible de manera nativa y causa problemas al guardar en un archivo.

## Opciones consideradas
- Cambiar la implementación del servicio para utilizar una biblioteca diferente a Jackson que soporte LocalDate.
- Cambiar la definición de tipo de fecha del servicio de LocalDate a String para una fácil serialización con Jackson.
- Hacer una combinación de ambas opciones.

## Decisión tomada
Se ha decidido cambiar el tipo de datos de LocalDate a String en el servicio para su correcto almacenamiento.

## Argumentos:

- Jackson maneja nativamente Strings como tipo de datos, y convertir LocalDate a String es más fácil que utilizar una biblioteca adicional para manejar LocalDate.
- El cambio se hace de manera eficiente y sin afectar el rendimiento del servicio.
- Se mantendrá la precisión de las fechas en la implementación del servicio, asegurando que los datos sean útiles para su uso en el futuro.
- Esta solución sigue las buenas prácticas de diseño y programación, ya que la implementación se mantendrá simple y fácil de entender.
