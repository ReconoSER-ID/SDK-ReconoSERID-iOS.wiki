# Guardar Log Resultados Móvil #

Método para guardar la información de los resultados móviles

```
#!swift

func saveLogMobile(guidProcess:String, totalScore:Double, documentScore:Double, faceScore:Double, analysisObject:AnalysisObject, findBD:Bool, completionHandler: @escaping (RespuestaTransaccion?, String?) -> ()) 

```

## Parámetros ##

Parámetro               | Tipo          |  Requerido    |  Descripción
----------------------  | ------------- | ------------- | -------------
LogMobileResult	        | String        | SI            | Object	SI	Object con parámetros requeridos
CallbackLogMobileResult	| String        | SI            | Callback	SI	Retorna un RespondLogMobileResult

Parámetros LogMobileResult
Parámetro               | Tipo          |  Requerido    |  Descripción
----------------------  | ------------- | ------------- | -------------
analisisDocumento	| Double        | SI            | Puntuación del análisis del documento
analisisFacial	        | Double        | SI            | Puntuación del análisis facial
encontradoBD	        | Boolean       | SI            | Boolean que indica si está en bases de datos el ciudadano
objetoAnalisis	        | String        | SI            | Valor del análisis
procesoConvenioGuid	| String        | SI            | Identificación único del proceso del convenio
puntajeTotal	        | String        | SI            | Puntuación total del ciudadano

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error

### Ejemplo de implementación ###

```
#!swift
let guidProcess = "YourGuidConvenio"
let totalScore = "Puntuación total del ciudadano"
let documentScore = "Puntuación del análisis del documento"
let faceScore = "Puntuación del análisis facial"
let analysisObject = "Valor del análisis"

ServiciosOlimpia.sharedInstance.saveLogMobile(guidProcess: guidProcess, totalScore: totalScore, documentScore:Double, faceScore:Double, analysisObject:AnalysisObject, findBD:Bool, completionHandler: @escaping (RespuestaTransaccion?, String?) -> ()) 
            self.view.hideLoader()
            
//Implementación ...

}
```

[Home](Home)
