# Validar Fuente #

Método para validar las fuentes (rostros) de un ciudadano que se encuentre en bases de datos.

```
#!swift

func validateSource(guidConv:String, codPais:String, docNum:String, tipoDoc:String, imagen:String, completionHandler: @escaping ([ResultData]) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidConvenio       | String        | SI            | Identificador único de convenio
 codigoPais         | String        | SI            | Código del país asociado al ciudadano
 formato            | String        | SI            | Formato de la imagen capturada (PNG_B64 o JPG_B64)
 imagen             | String        | SI            | Valor en base64 del ciudadano
 numDocumento       | String        | SI            | Número de documento del ciudadano
 tipoDocumento      | String        | SI            | Tipo del documento del ciudadano


# RespuestaTransaccion #

Modelo que almacena el código y descripción de un error

Parámetro             | Tipo               |  Requerido    |  Descripción
--------------------- | ------------------ | ------------- | -------------
 esValido             | Bool               | SI            | Boolean que indica si es valido el resultado
 score                | Int                | SI            | Fecha asociada a la imagen
 resultado            | Int                | SI            | Formato de la imagen
 formato              | String             | SI            | Fuente de la imagen
 fechaImagen          | String             | SI            | Resultado de la consulta de la imagen
 fuente               | String             | SI            | Puntaje de la consulta de la imagen


## ResultData ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error

### Ejemplo de implementación ###

```
#!swift

let guidConvenio = "YourGuidConvenio"
let codigoPais = "Coding del pais"
let numDocumento = "Numero de documento"
let tipoDocumento = "Tipo de documento"
let Imagen = "imagen en Base64"
let Formato = "PNG_B64"

ServiciosOlimpia.sharedInstance.validateSource(guidConv: guidConvenio, codPais: codigoPais, docNum: numDocumento, tipoDoc: tipoDocumento, imagen: Imagen, formato: Formato , completionHandler: @escaping ([ResultData]) -> ()) {
            self.view.hideLoader()
            
//Implementación ...

}
```

[Home](Home)