# Validar preguntas demográficas #

Método para validar que las repuestas enviadas por el ciudadano seanlas esperadas para procesar un puntaje (SCORE) y determinar si se da el OK en la validación.

```
#!swift

func validarRespuestaDemograficas(guidCiu: String, idCuestionario:String, registroCuestionario:Int, respuestas:[RespuestasIn], completionHandler: @escaping (ValidarRespuestaDemografica?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro               | Tipo            |  Requerido    |  Descripción
----------------------- | --------------- | ------------- | -------------
 guidCiu                | String          | SI            | Es el identificador único del ciudadano
 idCuestionario         | String          | SI            | Es el identificador del cuestionario
 registroCuestionario   | Int             | SI            | Es el número de registro del cuestionario
 respuestas.            | [RespuestasIn]  | SI            | Array del objeto RespuestasIn
 completionHandler      | Callback        | SI            | Retorna un objeto "ValidarRespuestaDemografica" o un objeto "ErrorEntransaccion"

# RespuestasIn #

Parámetro         | Tipo           |  Requerido    |  Descripción
----------------- | -------------- | ------------- | -------------
 idPregunta       | String         | SI            | Es el identificador de la pregunta
 idRespuesta      | String         | SI            | Es el identificador de la respuesta

# ValidarRespuestaDemografica #

Parámetro               | Tipo                   |  Requerido    |  Descripción
----------------------- | ---------------------- | ------------- | -------------
 score                  | String                 | SI            | Es el puntaje máximo según la validación
 esValido               | Bool                   | SI            | Es la aceptación o no de la validación.
 respuestaTransaccion   | RespuestaTransaccion   | SI            | Respuesta de la transacción

# RespuestaTransaccion #

Modelo que almacena el código y descripción de un error

Parámetro             | Tipo               |  Requerido    |  Descripción
--------------------- | ------------------ | ------------- | -------------
 esExitosa            | Bool               | SI            | Estado de respuesta
 errorEntransaccion   | ErrorEntransaccion | SI            | Error de transacción

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error

### Ejemplo de implementación ###

```
#!swift
let guidCiu: String = "TuGuidCiu"
let idCuestionario: String = "TuIdCuestionario"
let registroCuestionario: Int = "TuRegistroCuestionario"
let respuestas: [RespuestasIn] = TusRespuestas

ServiciosOlimpia.sharedInstance.validarRespuestaDemograficas(guidCiu: guidCiu, idCuestionario: idCuestionario, registroCuestionario: registroCuestionario, respuestas: respuestas, completionHandler: {(validarRespuestaDemografica, error) in
             
//Implementación ...

})
```

[Home](Home)