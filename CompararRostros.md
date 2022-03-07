# Comparar Rostros #

Método para comparar los rostros de un ciudadano que se encuentre en bases de datos.

```
#!swift

func ComparRostro(rostro1: String, rostro2: String, completionHandler: @escaping (ValidacionCompararRostro?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro                | Tipo          |  Requerido    |  Descripción
------------------------ | ------------- | ------------- | -------------
guidConvenio	         | Object        | SI            | Identificación único del convenio
rostro1	                 | String        | SI            | Valor en base64 del ciudadano1
formato1	         | String        | SI            | Formato de la imagen capturada (PNG_B64 o JPG_B64)
rostro2. 	         | String        | SI            | Valor en base64 del ciudadano2
formato2	         | String        | SI            | Formato de la imagen capturada (PNG_B64 o JPG_B64)
ciudadanoGuid	         | Object        | SI            | Identificación único del ciudadano
procesoConvenioGuid	 | Object        | SI            | Identificación único del proceso del convenio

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
let guidConvenio = "YourGuidConvenio"
let rostro1 = "Texto Base64 imagen"
let rostro2 = "Texto Base64 imagen"
let formato1 = "PNG_B64"
let formato2 = "PNG_B64"


ServiciosOlimpia.sharedInstance.ComparRostro(rostro1: rostro1, rostro2: rostro2, completionHandler: @escaping (ValidacionCompararRostro?, ErrorEntransaccion?) -> ())
            
     self.view.hideLoader()
            
//Implementación ...

})
```

[Home](Home)