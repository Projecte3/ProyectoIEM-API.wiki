# Wiki API

Este código es un servidor Node.js que utiliza el framework Express.js para crear una API con dos endpoints para interactuar con una base de datos MySQL.

## Dependencias

- `express`: framework web para Node.js
- `fs`: módulo integrado de Node.js para operaciones de sistema de archivos
- `url`: módulo integrado de Node.js para manejo de URL
- `mysql2`: controlador de base de datos MySQL
- `post.js`: módulo para manejar solicitudes HTTP POST

## Funciones

### wait

La función `wait()` recibe un parámetro en milisegundos y devuelve una promesa que se resuelve después de que haya pasado el tiempo especificado.

### set_record

La función `set_record()` es una función asíncrona que maneja solicitudes HTTP POST al endpoint `/set_record`. Obtiene los datos del cuerpo de la solicitud utilizando la función `getPostObject()` del módulo `post.js`, crea una conexión MySQL utilizando la función `queryDatabase()` e inserta los datos en la base de datos. Luego devuelve un objeto JSON con un mensaje de estado y el resultado de la operación.

### get_ranking

La función `get_ranking()` es una función asíncrona que maneja solicitudes HTTP POST al endpoint `/get_ranking`. Obtiene los datos del cuerpo de la solicitud utilizando la función `getPostObject()` del módulo `post.js`, crea una conexión MySQL utilizando la función `queryDatabase()` y recupera una lista de clasificación de la base de datos. Luego devuelve un objeto JSON con un mensaje de estado y la lista de clasificación.

### queryDatabase

La función `queryDatabase()` recibe una consulta MySQL como parámetro y devuelve una promesa que se resuelve con los resultados de la consulta. Crea una conexión MySQL utilizando los parámetros definidos en la función, realiza la consulta y cierra la conexión.

## Configuración del Servidor

El servidor se configura utilizando Express.js. Publica los archivos estáticos de la carpeta `public` utilizando la función `express.static()`. Escucha las solicitudes HTTP en el puerto definido en la constante `port`, y cuando se establece una conexión, llama a la función `appListen()` para registrar la URL del servidor en la consola.

## Configuración de MySQL

Los parámetros de la base de datos MySQL se definen como variables de entorno. Si no están definidos, se utilizan los valores predeterminados.

La función `queryDatabase()` crea una nueva conexión MySQL para cada consulta y la cierra después de que se realiza la consulta.