# Finalizar Proceso #

Método para finalizar el proceso de un ciudadano que se encuentra en la base de datos.

```
#!swift

func func FinalizarProceso(guidProcess:String, completionHandler: @escaping (RespuestaTransaccion?, ErrorEntransaccion?) -> ()) 

```

## Parámetros Entrada ##

Parámetro               | Tipo          |  Requerido    |  Descripción
----------------------- | ------------- | ------------- | -------------
idProceso	        | String        | SI            | Id asociado al proceso a finalizar
completionHandler       | Callback      | SI            | Retorna un Boolean y RespuestaTransaccion



## Parámetros Boolean ##

Parámetro               | Tipo          |  Requerido    |  Descripción
----------------------- | ------------- | ------------- | -------------
esExitosa	        | Boolean       | SI            |  Boolean que me indica si el finalizado del proceso ha quedado bien
RespuestaTransaccion	| Object        | SI            |  Objeto que describe si el servicio fue o no consultado

### Ejemplo de implementación ###

```
#!swift
let guidConvenio = "YourGuidConvenio"

ServiciosOlimpia.sharedInstance.FinalizarProceso(guidProcess: guidConvenio, completionHandler: {(RespuestaTransaccion, error) in
            self.view.hideLoader()
            
//Implementación ...

})
```

[Home](Home)
