# Guardar log error #

Método para guardar log de error de la aplicación.

```
#!swift

func guardarlogError(error:GuardarLogErrorIn, completionHandler: @escaping (GuardarLogError?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo               |  Requerido    |  Descripción
------------------- | ------------------ | ------------- | -------------
 GuardarLogErrorIn  | GuardarLogErrorIn  | SI            | Objeto GuardarLogErrorIn
 completionHandler  | Callback           | SI            | Retorna un objeto "GuardarLogError" o un objeto "ErrorEntransaccion"

# GuardarLogErrorIn #

Parámetro           | Tipo               |  Requerido    |  Descripción
------------------- | ------------------ | ------------- | -------------
 guidConv           | String             | SI            | Identificador único del convenio
 texto              | String             | SI            | Texto descriptivo del mensaje de error
 componente         | String             | SI            | Nombre del componente del error
 usuario            | String             | SI            | Usuario que utiliza la aplicación

# GuardarLogError #

Parámetro             | Tipo               |  Requerido    |  Descripción
--------------------- | ------------------ | ------------- | -------------
 esExitosa            | Bool               | SI            | Estado de respuesta
 errorEntransaccion   | ErrorEntransaccion | SI            | Error de transacción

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
let error: GuardarLogErrorIn = TuGuardarLogErrorIn

ServiciosOlimpia.sharedInstance.guardarlogError(error: error, completionHandler: {(guardarLogError, error) in
            
//Implementación ...

})
```

[Home](Home)