# Solicitud Proceso #

Método para solicitar un proceso, en el cual el ciudadano va a realizar posterior registro o un enrolamiento.

```
#!swift

func SolicitudProceso(solicitudProceso: SolicitudProceso, completionHandler: @escaping (ConsultarConvenio?, ErrorEntransaccion?) -> ())

```
## Parámetros ##

Parámetro               | Tipo          |  Requerido    |  Descripción
----------------------- | ------------- | ------------- | -------------
SolicitudProceso        | Object        | SI            |  Objeto asociado a la creación de la solicitud de un proceso
CallbackSolicitudProceso| Object        | SI            |  Retorna un ConsultarCiudadano y RespuestaTransaccion


# Parámetros SolicitudProceso #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
guidConv	      | Bool                  |  Identificador único de convenio
asesor	              | String                |  Identificador único de asesor
sede	              | String                |  Identificador único de sede
codigoCliente	      | String                |  Identificador único de código cliente
infCandidato	      | String                |  Información asociada al candidato
isFinalizado	      | Bool                  |  Indicador si deseo finalizar el proceso o no
Ciudadano	      | Object                |  Objeto asociado a la creación de la solicitud de un ciudadano
estado	              | Bool                  |  1 Para salvar ciudadano, 2 para validar biometria

# Parámetros Ciudadano #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
tipoDoc	              | String                |  Es el tipo de documento del ciudadano
numDoc	              | String                |  Es el número de documento del ciudadano
email	              | String                |  Es el email del ciudadano
celular	              | String                |  Es el número de celular del ciudadano
prefCelular	      | String                |  Es prefijo del número de celular del ciudadano

# Parámetros  RespuestaTransaccion #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
procesoConvenioGuid.  | String                |  Identificador único del proceso de convenio
estadoProceso	      | int                   |  Descripción que informa el estado del proceso
guidCiu	              | String                |  Identificador único del proceso del ciudadano
RespuestaTransaccion. | Object                |  Objeto que describe si el servicio fue o no consultado correctamente

### Ejemplo de implementación ###
```
#!swift
        var citizen:Dictionary<String, Any> = Dictionary()
        citizen["TipoDoc"] = solicitudProceso.ciudadano.typeDoc
        citizen["NumDoc"] = solicitudProceso.ciudadano.numDoc
        citizen["Email"] = solicitudProceso.ciudadano.email
        citizen["Celular"] = solicitudProceso.ciudadano.phone
        
        var data:Dictionary<String, Any> = Dictionary()
        data["GuidConv"] = solicitudProceso.guidConv
        data["Asesor"] = solicitudProceso.asesor
        data["Sede"] = solicitudProceso.sede
        data["CodigoCliente"] = solicitudProceso.codigoCliente
        data["InfCandidato"] = solicitudProceso.infCandidato
        data["Finalizado"] = solicitudProceso.finalizado
        data["Ciudadano"] = citizen
        data["estado"] = solicitudProceso.estado

ServiciosOlimpia.sharedInstance.SolicitudProceso(solicitudProceso: data, completionHandler: {(consultarConvenio, error) in
            self.view.hideLoader()
            
//Implementación ...

})
```

[Home](Home)