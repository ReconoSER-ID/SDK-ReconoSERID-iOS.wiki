# Validar Biometría #

Método que valida la autenticidad de una biometría vs la que esta guardada en la base de datos.

```
#!swift

func validarBiometria(validarBiometria:ValidarBiometriaIn, completionHandler: @escaping (ValidarBiometria?, ErrorEntransaccion?) -> ())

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
 biometria            | String                |  Datos biométricos
 formato              | String                |  Tipo de formato de imagen
 subTipo.             | String                |  Subtipo asociado al tipo de biometria a validar 

# Subtipo #
![Captura de Pantalla 2019-08-08 a la(s) 2.14.48 p. m..png](https://bitbucket.org/repo/xXM7XbG/images/2543850953-Captura%20de%20Pantalla%202019-08-08%20a%20la%28s%29%202.14.48%20p.%20m..png)
# ValidarBiometria #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 esValido             | Bool                  |  Es la aceptación o no de la validación
 score                | String                |  Es el puntaje máximo según la validación
 intentos             | Int                   |  Cantidad de intentos del ciudadano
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