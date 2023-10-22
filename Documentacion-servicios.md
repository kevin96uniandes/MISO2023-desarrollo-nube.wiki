# Documentación servicios aplicación conversor

## Registrar usuario

**URL**
- **Endpoint:** `/api/auth/signup`
- **Método:** `POST`
- **Requiere autenticación:** No (JWT)

## Descripción
Este servicio permite registrar un nuevo usuario

## Parámetros de Solicitud

- `username` (cadena, obligatorio): Usuario.
- `password1` (cadena, obligatorio): Contraseña de la aplicación.
- `password2` (cadena, obligatorio): Confirmación de la contraseña, debe ser igual a password 1.
- `email` (cadena, obligatorio): email del usuario.

## Ejemplo de request
 ```json
{
    "username": "kevin-3",
    "password1": "Pride1@soil",
    "password2": "Pride1@soil",
    "email": "k_meldnu4r12@hotmeil.com"
}
 ```

## Respuesta

- **Código de Estado 200:** La solicitud se ha completado con éxito
- Ejemplo de respuesta exitosa:
```json
   {
    "email": "k_meldnu4r12@hotmeil.com",
    "id": "3",
    "password": "pbkdf2:sha256:260000$aBu85VbRJmLf6aEq$f7f100680d1be132daf97eee07519fe406fbc49f50e7944c5a35c5aa4de7f1b6",
    "username": "kevin-3"
   }
```

- **Código de Estado 400:** La solicitud ha fallado, generalmente debido a una autenticación incorrecta o falta de información.
   
```json
    {
      "mensaje": "Las contraseñas deben ser iguales"
    }
```

```json
    {
      "mensaje": "La contraseña debe tener mínimo 8 caracteres, al menos una mayúscula, al menos una minúscula y símbolos (!@#$%^&*)"
    }
```

```json
    {
      "mensaje": "El email ya se encuentra en uso"
    }
```

```json
    {
      "mensaje": "Formato de email incorrecto"
    }
```
```json
    {
      "mensaje": "El nombre de usuario ya se encuentra en uso"
    }
```


## Loguear usuario

**URL**
- **Endpoint:** `/api/auth/login`
- **Método:** `POST`
- **Requiere autenticación:** No (JWT)

## Descripción
Este servicio permite loguear un nuevo usuario

## Parámetros de Solicitud

- `username` (cadena, obligatorio): Usuario.
- `password` (cadena, obligatorio): Contraseña del usuario.

## Ejemplo de request
 ```json
{
    "username": "kevin-2",
    "password": "Pride1@soil"
}
 ```
## Respuesta

- **Código de Estado 200:** La solicitud se ha completado con éxito
- Ejemplo de respuesta exitosa:
```json
 {
    "__token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJmcmVzaCI6ZmFsc2UsImlhdCI6MTY5NzkzNTU1MSwianRpIjoiMjIwNDFiOTctYjFlMS00ZjA3LWEzODgtMzU4YTFkYTIwOTZhIiwidHlwZSI6ImFjY2VzcyIsInN1YiI6MiwibmJmIjoxNjk3OTM1NTUxLCJleHAiOjE2OTg3OTk1NTF9.gqu4_RT4YN_w29mr3bWuKLLXxF3rjmILsOBXyALrCHU",
    "id": 2,
    "mensaje": "Inicio de sesión exitoso"
}
```

- **Código de Estado 400:** La solicitud ha fallado, generalmente debido a una autenticación incorrecta o falta de información.
   
```json
    {
      "mensaje": "Usuario y contraseña son obligatorios"
    }
```

```json
    {
      "mensaje": "Credenciales incorrectas"
    }
```

## Convertir archivo

**URL**
- **Endpoint:** `/api/tasks`
- **Método:** `POST`
- **Requiere autenticación:** Si (JWT)

## Descripción
Este servicio permite enviar a procesar un archivo para su conversion

## Parámetros de Solicitud

- `fileName` (archivo, obligatorio): Archivo que se va a enviar a compartir.
- `newFormat` (cadena, obligatorio): extensión a convertr (solo esta contempladas mp4, webm, avi).

## Ejemplo de request
 ```form-data-multipart
{
    "fileName": "video_avi.avi",
    "password": "mp4"
}
 ```

## Respuesta

- **Código de Estado 200:** La solicitud se ha completado con éxito
- Ejemplo de respuesta exitosa:
```json
{
    "estado": "Ingresado",
    "extension_nueva": "mp4",
    "extension_original": "avi",
    "fecha_carga": "2023-10-22T00:30:11.930434",
    "fecha_procesamiento": null,
    "id": "7",
    "nombre_archivo": "7_video_avi.avi",
    "nuevo_archivo": "pending",
    "usuario_id": 2
}
```

- **Código de Estado 400:** La solicitud ha fallado, generalmente debido a una autenticación incorrecta o falta de información.
   
```json
    {
      "mensaje": "Debe enviar un archivo en el campo fileName"
    }
```

```json
    {
      "mensaje": "el archivo adjunto no es valido, recuerda que debe ser mp4, webm o avi"
    }
```

```json
    {
      "mensaje": "la extensión ingresada para convertir no es valida, recuerda que debe ser mp4, webm o avi"
    }
```

```json
    {
      "mensaje": "la extension del archivo ingresado y la extensión a compartir no deben ser las mismas"
    }
```

## Obtener estado conversión por id

**URL**
- **Endpoint:** `/api/tasks/<int:id>`
- **Método:** `GET`
- **Requiere autenticación:** Si (JWT)

## Descripción
Este servicio permite obtener el estado de proceso de conversion de un archivo y sus urls para descarga, por favor las urls retornadas en este servicio ejecutarlas en el navegador

## Parámetros de Solicitud
 No aplica

## Ejemplo de request
 No aplica

## Respuesta

- **Código de Estado 200:** La solicitud se ha completado con éxito
- Ejemplo de respuesta exitosa:
```json
{
    "tarea": {
        "estado": "convertido",
        "extension_nueva": "avi",
        "extension_original": "webm",
        "fecha_carga": "2023-10-22T00:13:52.393957",
        "fecha_procesamiento": "2023-10-22T00:15:06.432923",
        "id": "2",
        "nombre_archivo": "2_video_webm.webm",
        "nuevo_archivo": "2_converted.avi",
        "usuario_id": 2
    },
    "url archivo original": "http://localhost:5000/api/files/original/2_video_webm.webm",
    "url_archivo_convertido": "http://localhost:5000/api/files/convertido/2_converted.avi"
}
```

- **Código de Estado 400:** La solicitud ha fallado, generalmente debido a una autenticación incorrecta o falta de información.
   
```json
    {
      "mensaje": "Archivo no encontrado"
    }
```

## Obtener tareas asociadas al usuario

**URL**
- **Endpoint:** `/api/tasks`
- **Método:** `GET`
- **Requiere autenticación:** Si (JWT)

## Descripción
Este servicio permite obtener todos los procesos asociados a un usuario
## Parámetros de Solicitud

- `max` (numerico, opcional): numero de tareas que quiero ver, por defecto va null.
- `order` (numerico, obligatorio): manera de ordenar los registros, o ascendete, 1 descendente, por defecto va null.

## Ejemplo de request
```json
{
    "max": null,
    "order": null
}
```

## Respuesta

- **Código de Estado 200:** La solicitud se ha completado con éxito
- Ejemplo de respuesta exitosa:
```json
{
    "tareas": [{
        "estado": "convertido",
        "extension_nueva": "avi",
        "extension_original": "webm",
        "fecha_carga": "2023-10-22T00:13:52.393957",
        "fecha_procesamiento": "2023-10-22T00:15:06.432923",
        "id": "2",
        "nombre_archivo": "2_video_webm.webm",
        "nuevo_archivo": "2_converted.avi",
        "usuario_id": 2
    }]
}
```


## Eliminar tareas y archivos asociadas al usuario

**URL**
- **Endpoint:** `/api/tasks/<int:id>`
- **Método:** `DELETE`
- **Requiere autenticación:** Si (JWT)

## Descripción
Este servicio permite eliminar una tarea junto con sus archivos, tanto el original como el procesado, esto debe ocurrir solo en caso de que el estado le tarea sea procesado

## Parámetros de Solicitud

No aplica

## Ejemplo de request

No aplica

## Respuesta

- **Código de Estado 200:** La solicitud se ha completado con éxito
- Ejemplo de respuesta exitosa:
```json
{
    "mensaje": "Tarea con el id {id} eliminada con exito"
}
```

```json
{
    "mensaje": "La tarea con id {id} se encuentra en estado {estado.estado}, debe esperar a que termine de procesar"
}
```
- **Código de Estado 401:** La solicitud ha fallado, generalmente debido a una autenticación incorrecta o falta de información.
```json
{
    "mensaje": "Tarea no encontrada con id {id}"
}
```