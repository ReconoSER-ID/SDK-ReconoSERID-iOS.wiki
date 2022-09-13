# Consultar Validación #

Método para consultar una validación

```swift
#!swift

public func checkValidation(request: CheckValidationRequest, completionHandler: @escaping (CheckValidationResponse?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

| Parámetro                   | Tipo   | Requerido | Descripción                                                 |
| --------------------------- | ------ | --------- | ----------------------------------------------------------- |
| CheckValidationRequest      | Object | SI        | Objeto asociado a la creación de la solicitud de validación |
| CallbackConsultarValidación | Object | SI        | Retorna un CheckValidationResponse y ErrorEntransaccion     |


# Parámetros CheckValidationRequest #

| Parámetro           | Tipo   | Requerido | Descripción                                                  |
| ------------------- | ------ | --------- | ------------------------------------------------------------ |
| guidConv            | String | SI        | Identificador único de convenio                              |
| procesoConvenioGuid | String | SI        | Identificador del proceso convenio                           |
| usuario             | String | SI        | Nombre del asesor que se entregó con las credenciales del convenio |
| clave               | String | SI        | Clave del asesor que se entregó con las credenciales del convenio |

# Parámetros  ErrorEntransaccion #

| Parámetro   | Tipo   | Requerido | Descripción                |
| ----------- | ------ | --------- | -------------------------- |
| codigo      | String | SI        | Código del error           |
| descripcion | String | SI        | Descripción del error      |
| data        | Object | SI        | Datos en detalle del error |

# Parámetros  ErrorResponse (data) #

| Parámetro | Tipo   | Requerido | Descripción                |
| --------- | ------ | --------- | -------------------------- |
| Data      | String | SI        | Datos del error            |
| Code      | String | SI        | Código del error           |
| CodeName  | Object | SI        | Nombre del codigo de error |

# Parámetros  DataError (Data) #

| Parámetro | Tipo   | Requerido | Descripción       |
| --------- | ------ | --------- | ----------------- |
| Mesage    | String | SI        | Mensaje del error |

# Parámetros CheckValidationResponse #

| Parámetro | Tipo   | Descripción                                     |
| --------- | ------ | ----------------------------------------------- |
| code      | Int    | Código asociado a la consulta del servicio      |
| data      | Object | Objeto que contiene la solicitud del ciudadano  |
| codeName  | String | Descripción asociada a la consulta del servicio |

# Parámetros Data #

| Parámetro                  | Tipo   | Descripción                                                  |
| -------------------------- | ------ | ------------------------------------------------------------ |
| guidConv                   | String | Identificador de la solicitud                                |
| procesoConvenioGuid        | String | Identificador del proceso                                    |
| primerNombre               | String | Primer nombre del ciudadano                                  |
| segundoNombre              | String | Segundo nombre del ciudadano                                 |
| primerApellido             | String | Primer apellido del ciudadano                                |
| segundoApellido            | String | Segundo apellido del ciudadano                               |
| tipoDoc                    | String | Tipo de documento del ciudadano                              |
| numDoc                     | String | Numero de documento del ciudadano                            |
| email                      | String | Dirección de correo electrónico del ciudadano                |
| celular                    | String | Numero del celular del ciudadano                             |
| asesor                     | String | Asesor que creo el proceso                                   |
| sede                       | String | Codigo de la sede asociada al proceso                        |
| nombreSede                 | String | Nombre de la sede asociada al proceso                        |
| codigoCliente              | String | Código asignado al proceso por el cliente                    |
| estadoProceso              | Int    | Tipo del proceso - 1. Enrolamiento - 2. Validación           |
| estadoDescripcion          | String | Estado de la descripción                                     |
| aprobado                   | Bool   | Estado de la validación                                      |
| cancelado                  | Bool   | Estado cancelado del proceso                                 |
| motivoCancelacion          | String | Descripción de la cancelación del proceso                    |
| finalizado                 | Bool   | Estado de si el proceso se ha finalizado                     |
| encontradoEnFuente         | Bool   | Estado de si los datos biométricos fueron encontrados en base de datos de ReconoserID |
| comparacionRostroDocumento | Bool   | Validación facial contra la foto del documento correcta      |
| scoreRostroDocumento       | Int    | Score de la validación facial contra la foto del documento   |
| fechaRegistro              | String | Fecha y hora en que se creo el proceso                       |
| fechaFinalizacion          | String | Fecha y hora en que finalizo el proceso                      |
| servicios                  | Object | Arreglo de objetos con los detalles de cada servicio validado. |

### Ejemplo de implementación ###

```swift
#!swift
        let request = CheckValidationRequest(guidConv: "guidConv",
                                             procesoConvenioGuid: "procesoConvenioGuid",
                                             usuario: "usuario",
                                             clave: "clave")
        
        ServiciosOlimpia.sharedInstance.checkValidation(request: request) { response, error in
            //Implementación
        }                                                        
}
```

[Home](Home)