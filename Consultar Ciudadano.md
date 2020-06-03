# Consultar Ciudadano #

Método para validar el status de un ciudadano, para determinar en qué etapa esta, y que servicios a concluido

```
#!swift

func consultarCiudadano(guidCiu:String, completionHandler: @escaping (ConsultarCiudadano?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidCiu            | String        | SI            | Es el identificador único del ciudadano
 completionHandler  | Callback      | SI            | Retorna un objeto "ConsultarCiudadano" o un objeto "ErrorEntransaccion"

# ConsultarCiudadano #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 ciudadano            | Ciudadano             |  Es el objeto que describe   al ciudadano y los campos que este ya diligencio.
 status               | [Status]              |  Es una lista del objeto status con los servicios que   aprobó en el sistema.
 respuestaTransaccion | String                |  Respuesta de la transacción

# Ciudadano #

Parámetro            | Tipo               |  Requerido    |  Descripción
-------------------- | ------------------ | ------------- | -------------
 guidCiu             | String             | SI            | Identificador del ciudadano
 guidConv            | String             | SI            | Identificación única de convenio
 tipoDoc             | String             | SI            | Tipo de documento
 numDoc              | String             | SI            | Número del documento
 email               | String             | SI            | Correo electrónico del cliente
 codPais             | String             | SI            | Código del país
 celular             | String             | SI            | Número de teléfono móvil
 datosAdi            | String             | SI            | Datos adicionales

# Status #

Parámetro            | Tipo               |  Requerido    |  Descripción
-------------------- | ------------------ | ------------- | -------------
 servicio            | String             | SI            | Es el nombre del servicio
 terminado           | Bool               | SI            | Es   validación   para   saber   si   elciudadano lo uso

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

ServiciosOlimpia.sharedInstance.consultarCiudadano(guidCiu: guidCiu, completionHandler: {(consultarCiudadano, error) in
             
//Implementación ...

})
```

[Home](Home)