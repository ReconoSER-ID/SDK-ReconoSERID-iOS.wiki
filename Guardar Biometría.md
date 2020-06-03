# Guardar Biometría #

Método para guardar la información biométrica de un ciudadano.

```
#!swift

func guardarBiometria(biometria:GuardarBiometriaIn, completionHandler: @escaping (GuardarBiometria?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro             | Tipo                 |  Requerido    |  Descripción
--------------------- | -------------------- | ------------- | -------------
 GuardarBiometriaIn   | GuardarBiometriaIn   | SI            | Objeto GuardarBiometriaIn
 completionHandler    | Callback             | SI            | Retorna un objeto "GuardarBiometria" o un objeto "ErrorEntransaccion"

# GuardarBiometriaIn #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidCiu              | String                |  Identificación único del ciudadano
 idServicio           | String                |  Id del servicio
 subtipo              | String                |  Diferencia el servicio
 valor                | String                |  Datos biométricos
 formato              | String                |  Tipo de formato de imagen
 datosAdi             | String                |  Datos adicionales
 usuario              | String                |  Usuario que guarda información

# Subtipo #
![Captura de Pantalla 2019-08-08 a la(s) 2.14.48 p. m..png](https://bitbucket.org/repo/xXM7XbG/images/2543850953-Captura%20de%20Pantalla%202019-08-08%20a%20la%28s%29%202.14.48%20p.%20m..png)
# GuardarBiometria #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidBio              | String                |  Identificador único de biometría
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
let guardarBiometriaData: GuardarBiometriaIn = YourGuardarBiometriaData

ServiciosOlimpia.sharedInstance.guardarBiometria(biometria: guardarBiometriaData, completionHandler:{(guardarBiometria, error) in
            
//Implementación ...

})
```

[Home](Home)