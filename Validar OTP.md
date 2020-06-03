# Validar OTP #

Método para realizar la validación de la OTP del servidor con la que envió el ciudadano.

```
#!swift

func validarOTP(guidOTP:String, datosOTP:String, completionHandler: @escaping (ValidarOTP?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidOTP            | String        | SI            | Es el identificador único de la OTP
 datosOTP           | String        | SI            | Es una cadena que contiene un código de verificación
 completionHandler  | Callback      | SI            | Retorna un objeto "ValidarOTP" o un objeto "ErrorEntransaccion"

# ValidarOTP #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 esValida             | Bool                  |  Es la respuesta de la validación que se realizó con la OTP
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