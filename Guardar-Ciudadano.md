# Guardar Ciudadano #

Método para guardar la información del registro de un ciudadano.

```
#!swift

func guardarCiudadano(ciudadano:CiudadanoIn, completionHandler: @escaping (GuardarCiudadano?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 ciudadano          | CiudadanoIn   | SI            | Objeto CiudadanoIn
 completionHandler  | Callback      | SI            | Retorna un objeto "GuardarCiudadano" o un objeto "ErrorEntransaccion"

# CiudadanoIn #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidConv             | String                |  Identificación única de convenio
 guidCiu              | String                |  Identificador del ciudadano
 tipoDoc              | String                |  Tipo de documento
 numDoc               | String                |  Número del documento
 email                | String                |  Correo electrónico del cliente
 celular              | String                |  Número de teléfono móvil
 datosAdi             | String                |  Datos adicionales
 procesoConvGuid      | String                |  Identificador del proceso convenio
 asesor               | String                |  Login del asesor
 sede                 | String                |  Código de la sede
 CodPais              | String                |  Código del pais

# GuardarCiudadano #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidCiu              | String                |  Identificador único del ciudadano
 primerNombre         | String                |  Primer nombre del ciudadano
 segundoNombre        | String                |  Segundo nombre del ciudadano
 primerApellido       | String                |  Primer apellido del ciudadano
 segundoApellido      | String                |  Segundo apellido del ciudadano
 vivo                 | Bool                  |  Indica si está vivo el ciudadano
 estadoDoc            | String                |  Estado del documento
 fechaExp             | String                |  Fecha de expedición del documento
 fechaNac             | String                |  Fecha de nacimiento del ciudadano
 localizacion         | String                |  Usuario que guardó la información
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
let ciudadano:CiudadanoIn = YourCiudadanoIn

ServiciosOlimpia.sharedInstance.guardarCiudadano(ciudadano: ciudadano, completionHandler: {(guardarCiudadano, error) in
                       
//Implementación ...

})
```

[Home](Home)