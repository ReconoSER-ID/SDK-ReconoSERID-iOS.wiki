# Consultar Fuente #

Método para consultar sí un ciudadano se encuentra en la base de datos.

```
#!swift

func consultSource(guidConv:String, codPais:String, docNum:String, tipoDoc:String, completionHandler: @escaping (Bool?) -> ())
```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidConv           | String        | SI            | Identificador único de convenio
 codPais            | String        | SI            | Datos adicionales
 docNum             | String        | SI            | Numero de documento
 tipoDoc            | String        | SI            | Tipo de documento
 completionHandler  | Callback      | SI            | Retorna un objeto "ConsultarConvenio" o un objeto "ErrorEntransaccion"

## serviciosConv ##

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 data                 | NSDictionary          |  Id del servicio
 esperaReintentos     | Int                   |  Tiempo de espera entre reintento 

# Parámetros Data #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | -------------  
existe	              | Boolean               |  Boolean que indica si existe o no en bases de datos
completionHandler     | Boolean               | 

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error

### Ejemplo de implementación ###

```
#!swift
let guidConv = "YourGuidConvenio"
let codPais = "Coding del pais"
let docNum = "Numero de document"
let tipoDoc = "Tipo de documento"

ServiciosOlimpia.sharedInstance.consultSource(guidConv:String, codPais:String, docNum:String, tipoDoc:String, completionHandler: @escaping (Bool?) -> ()) in
     
     self.view.hideLoader()
            
//Implementación ...

})
```

[Home](Home)