# Validar Biometría #

Método que valida la autenticidad de una biometría vs la que esta guardada en la base de datos.

```
#!swift

func validarBiometria(validarBiometria:ValidarBiometriaIn, completionHandler: @escaping (ValidarBiometria?, ErrorEntransaccion?) -> ())

```
```diff
- Próximamente nuevo Validar Biometría
```

```
#!swift

```

## Parámetros ##

Parámetro             | Tipo                 |  Requerido    |  Descripción
--------------------- | -------------------- | ------------- | -------------
 ValidarBiometriaIn   | ValidarBiometriaIn   | SI            | Objeto ValidarBiometriaIn
 completionHandler    | Callback             | SI            | Retorna un objeto "ValidarBiometria" o un objeto "ErrorEntransaccion"

# ValidarBiometriaIn #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidCiu              | String                |  Identificación único del ciudadano
 idServicio           | String                |  Id del servicio
 biometria            | String                |  Primera Imagen
 formato              | String                |  Tipo de formato de primera imagen
 biometriaGesto       | String                |  Segunda Imagen 
 formatoGesto         | String                |  Tipo de formato de segunda imagen
 subTipo              | String                |  Subtipo asociado al tipo de biometria a validar 

# Subtipo #

# ValidarBiometria #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 esValido             | Bool                  |  Es la aceptación o no de la validación
 score                | String                |  Es el puntaje máximo según la validación
 intentos             | Int                   |  Cantidad de intentos del ciudadano
 resultado            | String                |  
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
let biometricData: ValidarBiometriaIn = YourValidarBiometriaIn

ServiciosOlimpia.sharedInstance.validarBiometria(validarBiometria: biometricData, completionHandler:{(validarBiometria, error) in
            
//Implementación ...

})
```

[Home](Home)