# Wiki de GitHub para el código del servidor ProyectoIEM

El servidor está construido usando Node.js, Express.js y MySQL2.

## Requisitos

Para ejecutar este código, necesitarás:

- Node.js (v14 o superior)
- Servidor MySQL (v8 o superior)

## Endpoints

Este servidor proporciona varios endpoints para manejar las solicitudes HTTP:

### `/set_record`

Este endpoint recibe una solicitud POST con un objeto JSON que contiene los siguientes campos:

- `nom_jugador`: El nombre del jugador
- `cicle`: El nombre del ciclo (por ejemplo, "Microinformática y redes")
- `items_correctes`: El número de respuestas correctas
- `items_incorrectes`: El número de respuestas incorrectas

### Algoritmo de puntuacion

El endpoint calcula la puntuación en función del número de respuestas correctas e incorrectas y el tiempo que se tarda en completar la actividad. Luego inserta un nuevo registro en la tabla `ranking` en la base de datos.

### `/get_ranking`

Este endpoint recibe una solicitud POST con un objeto JSON que contiene los siguientes campos:

- `element_inici`: El índice del primer registro que se va a recuperar (comenzando desde 1)
- `nombre_elements`: El número de registros que se van a recuperar (máximo 20)

El endpoint recupera el número especificado de registros de la tabla `ranking` en la base de datos, ordenados por puntuación en orden descendente.

### `/get_ranking_all`

Este endpoint recibe una solicitud POST sin parámetros.

El endpoint recupera todos los registros de la tabla `ranking` en la base de datos, ordenados por puntuación en orden descendente.

### `/get_families`

Este endpoint recibe una solicitud POST sin parámetros.

El endpoint recupera todos los registros de la tabla `families_profesionals` en la base de datos.

### `/get_cicles`

Este endpoint recibe una solicitud POST con un objeto JSON que contiene los siguientes campos:

- `familiaNom`: El nombre de la familia de profesiones (por ejemplo, "Informática y comunicaciones").

El endpoint recupera todos los registros de la tabla `cicles` en la base de datos que pertenecen a la familia de profesiones especificada.

### `/get_totems`

Este endpoint recibe una solicitud POST con un objeto JSON que contiene los siguientes campos:

- `cicleNom`: El nombre del ciclo (por ejemplo, "Microinformática y redes").

El endpoint recupera todos los registros de la tabla `ocupacions` en la base de datos que pertenecen al ciclo especificado.

### `/ocultar_jugador`

Este endpoint recibe una solicitud POST con un objeto JSON que contiene los siguientes campos:

- `ip`: La dirección IP del jugador.

El endpoint establece el campo `ocult` de todos los registros en la tabla `ranking` con la dirección IP especificada en `true`.

## Dependencias

Este código del servidor depende de los siguientes paquetes de Node.js:

- express
- fs/promises
- url
- mysql2
