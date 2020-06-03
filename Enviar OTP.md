# Enviar OTP #

Método que solicita al servidor él envió de una OTP, para la validación de un correo o número móvil

```
#!swift

func enviarOTP(guidCiu:String, datosOTP:DatosOTP, completionHandler: @escaping (EnviarOTP?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 datosOTP           | DatosOTP      | SI            | Objeto Datos OTP
 completionHandler  | Callback      | SI            | Retorna un objeto "EnviarOTP" o un objeto "ErrorEntransaccion"

# DatosOTP #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 tipoOTP              | String                |  Tipo de OTP
 mensaje              | String                |  Mensaje

# EnviarOTP #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidOTP              | String                |  Es el identificador único de la OTP
 respuestaTransaccion | RespuestaTransaccion  |  Respuesta de la transacción  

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
let guidCiudadano = "YourGuidCiudadano"
let datosOTP = "YourDatosOTP"

ServiciosOlimpia.sharedInstance.enviarOTP(guidCiu: guidCiudadano, datosOTP: datosOTP, completionHandler: {(enviarOTP, error) in
            
//Implementación ...

})
```

[Home](Home)