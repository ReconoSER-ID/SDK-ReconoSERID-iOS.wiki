# Guardar Biometría #

Método para guardar la información biométrica de un ciudadano.

```
#!swift

func guardarBiometria(biometria:GuardarBiometriaIn, completionHandler: @escaping (GuardarBiometria?, ErrorEntransaccion?) -> ())

```

### **Proximamente nuevo Guardar Biometría** ###

```
#!swift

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
 guidProcess         | String                |  Identificador único de convenio
 idServicio           | String                |  Id del servicio
 subtipo              | String                |  Diferencia el servicio
 valor                | String                |  Primera Imagen
 formato              | String                |  Tipo de formato de primera imagen
 biometriaGesto       | String                |  Segunda Imagen 
 formatoGesto         | String                |  Tipo de formato de segunda imagen
 datosAdi             | String                |  Datos adicionales
 usuario              | String                |  Usuario que guarda información
 guidConvenio   | String                | Identificador único de convenio 
 actualizar  | Bool            | default false no se actualiza la biometria. *true: se actualiza la biometria (re enrolamiento) 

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