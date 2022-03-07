### Obtener Proceso Ciudadano ###

Método para obtener el proceso de un ciudadano que se encuentra en la base de datos.

```
#!swift

func obteneProcesoCiudadano(guidConv: guidConvenio, TipDoc: TipDoc,  numDoc: numDoc, Telefono: Telefono, Biometría: Biometría, completionHandler: @escaping (ConsultarProceso?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
convenioGuid	    | String        | SI            | Identificador único de convenio
tipoDoc	            | String        | SI            | Es el tipo de documento del ciudadano
docNum	            | String        | SI            | Es el número de documento del ciudadano
telefono	    | String        | SI            | Es el número de teléfono del ciudadano

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro               | Tipo          |  Requerido    |  Descripción
----------------------- | ------------- | ------------- | -------------
estadoProceso	        | String        | SI            | Descripción que informa el estado del proceso
guidCiu	                | String        | SI            | Identificador único del ciudadano
procesoConvenioGuid	| String        | SI            | Identificador único del proceso de convenio
procesoConvenioId	| String        | SI            | Identificador único del proceso de convenio id
RespuestaTransaccion	| String        | SI            | Objeto que describe si el servicio fue o no consultado

### Ejemplo de implementación ###

```
#!swift
let guidConvenio = "YourGuidConvenio"
let TipDoc = "Tipo de identificacion"
let numDoc = "Numero de identification"
let Telefono = "Telefono"
let Biometría = "YourGuidConvenio"

ServiciosOlimpia.sharedInstance.obteneProcesoCiudadano(guidConv: guidConvenio, TipDoc: TipDoc,  numDoc: numDoc, Telefono: Telefono, Biometría: Biometría, completionHandler: {(consultarConvenio, error){
            self.view.hideLoader()
            
//Implementación ...

}
```

[Home](Home)