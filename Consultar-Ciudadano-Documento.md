# Consultar Ciudadano Documento #

Método para devolver el guidCiudadano, enviando el documento

```
#!swift

func consultarCiudadanoDocumento(documentNumber:String, completionHandler: @escaping (ConsultarCiudadanoDocumento?, ErrorEntransaccion?) -> ()){

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 convenioGuid       | String        | SI            | Es el identificador único del ciudadano
 numeroDocumento    | String        | SI            | Es el número del documento de la persona a consultar
 completionHandler  | Callback      | SI            | Retorna un objeto "ConsultarCiudadano" o un objeto "ErrorEntransaccion"

# ConsultarCiudadano #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 ciudadano            | Ciudadano             |  Es el objeto que describe   al ciudadano y los campos que este ya diligencio.
 status               | [Status]              |  Es una lista del objeto status con los servicios que   aprobó en el sistema.
 respuestaTransaccion | String                |  Respuesta de la transacción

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
let guidCiu: String = "YourGuidCiu"

ServiciosOlimpia.sharedInstance.consultarCiudadanoDocumento(documentNumber:String, completionHandler: {(consultarCiudadano, error) in
             
//Implementación ...

})
```

[Home](Home)