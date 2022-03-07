# Guardar Log OCR Documento #

Método para guardar la información del OCR asociado al documento.

```
#!swift

func guardarLogOCRDocumento(guidCitizen:String, guidProcess:String, document:Document, ParseDocumentData, completionHandler: @escaping (RespuestaTransaccion?, String?) -> ())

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

# Respuesta Guardar Log OCR Documento #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
esExitosa	      | Boolean               | Boolean	Indica si fue exitoso o no el proceso de guardado
ErrorEntransaccion    | String                | Respuesta de la transacción

### Ejemplo de implementación ###

```
#!swift
        var data:Dictionary<String, Any> = Dictionary()
        data["ciudadanoGuid"] = guidCitizen
        data["procesoConvenioGuid"] = guidProcess
        data["numeroDocumento"] = document.idNumber
        data["tipoDocumento"] = document.type
        data["primerNombre"] = document.firstName
        data["segundoNombre"] = document.secondName
        data["primerApellido"] = document.surname
        data["segundoApellido"] = document.secondSurname
        data["rh"] = document.rh
        data["fechaNacimiento"] = document.birthDate
        data["fechaExpedicionDoc"] = document.expeditionDate
        data["sexo"] = document.genre

ServiciosOlimpia.sharedInstance.guardarLogOCRDocumento(guidCitizen:String, guidProcess:String, document:Document, completionHandler: {(consultarConvenio, error) in
            self.view.hideLoader()
            
//Implementación ...

})
```

[Home](Home)
