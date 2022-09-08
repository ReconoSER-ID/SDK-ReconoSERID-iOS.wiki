# Consultar Pasos  #

Método que me indica los servicios que se tienen que realizar dado el tipo de proceso, en el cual se consultan los pasas dependiendo de los servicios disponibles.

```swift
#!swift

public func consultSteps(guidAgreementProcess: String, completionHandler: @escaping (ConsultStepsResponse?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

| Parámetro              | Tipo   | Requerido | Descripción                                               |
| ---------------------- | ------ | --------- | --------------------------------------------------------- |
| guidAgreementProcess   | String | SI        | Identificación único del proceso del convenio             |
| CallbackConsultarPasos | Object | SI        | Retorna un CheckValidationResponse y RespuestaTransaccion |

# Parámetros ConsultStepsResponse #

| Parámetro | Tipo   | Descripción                                                  |
| --------- | ------ | ------------------------------------------------------------ |
| code      | Int    | Código asociado a la consulta del servicio                   |
| data      | Object | Objeto que contiene la consulta de cada paso en cada servicio |
| codeName  | String | Descripción asociada a la consulta del servicio              |

# Parámetros Data #

| Parámetro            | Tipo   | Descripción                                                  |
| -------------------- | ------ | ------------------------------------------------------------ |
| servicios            | Object | Objeto que contiene la información de la consulta de cada paso en cada servicio |
| respuestaTransacción | Object | Objeto que describe si el servicio fue o no consultado       |

# Parámetros ServiceData #

| Parámetro   | Tipo | Descripción                            |
| ----------- | ---- | -------------------------------------- |
| servicioId  | Int  | Valor asociado al tipo de servicio     |
| subTipoId   | Int  | Valor asociado al subtipo de servicio  |
| orden       | Int  | Valor asociado a la orden del servicio |
| anversoOnly | Bool | Evalua si solamente verifica el anvers |



### Ejemplo de implementación ###

```swift
#!swift
let guidProcesoConvenio = "guidProcesoConvenio"

ServiciosOlimpia.sharedInstance.consultSteps(guidAgreementProcess: guidProcesoConvenio) { response, error in
        //Implementación
}
```

[Home](Home)