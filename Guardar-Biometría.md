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
 guidConvenio         | String                |  Identificador único de convenio
 idServicio           | String                |  Id del servicio
 subtipo              | String                |  Diferencia el servicio
 valor                | String                |  Datos biométricos
 formato              | String                |  Tipo de formato de imagen
 datosAdi             | String                |  Datos adicionales
 usuario              | String                |  Usuario que guarda información
 numDoc               | String                |  Numero de identification
 tipoDoc              | String                |  Tipo de identificación
 guidProcesoConvenio  | String                |  Identificador único del proceso del convenio


# Subtipo #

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