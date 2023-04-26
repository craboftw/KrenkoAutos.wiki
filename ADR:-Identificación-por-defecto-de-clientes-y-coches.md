## Contexto y declaración del problema

En el diseño inicial del proyecto, no se definió una forma predeterminada de identificar a los clientes y a las autocaravanas en el sistema. Esto ha llevado a cierta confusión y falta de coherencia en la identificación de los objetos en el código. Se requiere una decisión sobre la forma en que se deben identificar los clientes y las autocaravanas por defecto.

## Opciones consideradas

- Identificar a los clientes por su nombre y apellido, y a las autocaravanas por su modelo y marca.
- Identificar a los clientes por su número de identificación personal (DNI) y a las autocaravanas por su número de matrícula.

## Decisión tomada

Se ha decidido identificar a los clientes por su número de identificación personal (DNI) y a las autocaravanas por su número de matrícula.

## Argumentos

- El DNI es un identificador único y estándarizado que permite una fácil identificación y búsqueda de clientes.
- La matrícula es una identificación única y estándarizada para los coches y es fácil de recordar para los usuarios.
- Utilizar nombres, apellidos o modelos y marcas de autocaravanas puede llevar a problemas de homonimia o ambigüedad en el sistema.