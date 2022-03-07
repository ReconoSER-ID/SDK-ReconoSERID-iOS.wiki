# Guardar Log Barcode #

Método para guardar la información del barcode asociado al documento.

```
#!swift

func guardarLogBarcode(guidCitizen:String, guidProcess:String, document:DocumentParseDocumentData, completionHandler: @escaping (RespuestaTransaccion?, String?) -> ())

```

## Parámetros Entrada ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
ciudadanoGuid	    | String        | SI            | Identificación único del ciudadano
fechaExpedicionDoc  | String        | SI            | Fecha de expedición del ciudadano
fechaNacimiento	    | String        | SI            | Fecha de nacimiento del ciudadano
numeroDocumento	    | String        | SI            | Número de documento del ciudadano
primerApellido	    | String        | SI            | Primer apellido del ciudadano
primerNombre	    | String        | SI            | Primer nombre del ciudadano
procesoConvenioGuid | String        | SI            | Identificación único del proceso del convenio
rh	            | String        | SI            | rH del ciudadano
segundoApellido	    | String        | SI            | Segundo apellido del ciudadano
segundoNombre	    | String        | SI            | Segundo nombre ciudadano
tipoDocumento	    | String        | SI            | Tipo de documento del ciudadano
sexo	            | String        | SI            | Genero del ciudadano

# RespuestaTransaccion #

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 esExitosa          | String        | SI            | Código del error
 errorEntransaccion | String        | SI            | Descripción del error

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error

### Ejemplo de implementación ###

```
#!swift
let ciudadanoGuid = "YourGuidConvenio"
let procesoConvenioGuid = "YourDatosConvenio"

ServiciosOlimpia.sharedInstance.guardarLogBarcode(guidCitizen: ciudadanoGuid, guidProcess:procesoConvenioGuid, document:DocumentParseDocumentData, completionHandler: @escaping (RespuestaTransaccion?, String?) -> ()){ 
            self.view.hideLoader()
            
//Implementación ...

}
```

[Home](Home)