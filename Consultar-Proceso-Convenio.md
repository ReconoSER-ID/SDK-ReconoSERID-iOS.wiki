# Consultar Proceso Convenio  #

Método para consultar un proceso convenio

```swift
#!swift

public func consultAgreementProcess(guidAgreementProcess: String, completionHandler: @escaping (AgreementProcessResponse?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

| Parámetro                        | Tipo   | Requerido | Descripción                                             |
| -------------------------------- | ------ | --------- | ------------------------------------------------------- |
| guidAgreementProcess             | String | SI        | Identificación único del proceso del convenio           |
| CallbackConsultarProcesoConvenio | Object | SI        | Retorna un AgreementProcessResponse y ErrorEntransacion |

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

# Parámetros AgreementProcessResponse #

| Parámetro            | Tipo   | Descripción                                            |
| -------------------- | ------ | ------------------------------------------------------ |
| datos                | Object | Objeto que contiene la solicitud del ciudadano         |
| respuestaTransaccion | Object | Objeto que describe si el servicio fue o no consultado |

# Parámetros Datos #

| Parámetro           | Tipo    | Descripción                                                  |
| ------------------- | ------- | ------------------------------------------------------------ |
| guidConv            | String  | Identificador del convenio                                   |
| procesoConvenioGuid | String  | Identificador del proceso                                    |
| guidCiu             | String  | Identificador del ciudadano creado                           |
| primerNombre        | String  | Primer nombre del solicitante                                |
| segundoNombre       | String  | Segundo nombre del solicitante                               |
| primerApellido      | String  | Primer apellido del solicitante                              |
| segundoApellido     | String  | Segundo apellido del solicitante                             |
| infCandidato        | String  | Información de la compañia asociada, debe ir así: "{\"company\":\"companyName\"}" |
| tipoDoc             | String  | Tipo de documento del ciudadano al que se realiza la validación( CURP – Credencial para votar (INE), PPM - Pasaporte, CC cédula de ciudadanía, etc ) |
| numDoc              | String  | Número de documento del ciudadano al que se realiza la validación |
| email               | String  | Es donde llegara el link de validación de acuerdo a la opción seleccionada en tipo de |
| celular             | String  | Es donde llegara el link de validación de acuerdo a la opción seleccionada en tipo de |
| asesor              | String  | Nombre del asesor que se entregó con las credenciales del convenio |
| sede                | String  | Código de sede que se entregó con las credenciales del convenio |
| nombreSede          | String  | Nombre de sede que se entregó con las credenciales del convenio |
| codigoCliente       | String  | Código del cliente asociado del ciudadano creado             |
| ejecutarEnMovil     | Bool    | Si la solicitud del ciudadano fue hecha en un dispositivo móvil |
| estadoProceso       | Integer | Devuelve 1- si es enrolamiento y 2 – si es validación        |
| finalizado          | Bool    | Si la solicitud ya fue finalizada correctamente arroja un true |
| estadoForense       | Int     | Devuelve el valor asociado al estado forense (no obligatorio para el flujo) |
| fechaRegistro       | String  | Fecha de registro de la solicitud                            |
| fechaFinalizacion   | String  | Fecha de finalización de la solicitud                        |
| fechaExpedicion     | String  | Fecha de expedición del documento                            |
| luegarExpedicion    | String  | Lugar de expedición del documento                            |
| biometrias          | Object  | Biometrias del ciudadano                                     |

# Parámetros Biometria #

| Parámetro        | Tipo    | Descripción                                           |
| ---------------- | ------- | ----------------------------------------------------- |
| tipo             | String  | Devuelve el tipo de biometría realizada               |
| fuente           | String  | Devuelve la fuente de la biometría                    |
| score            | Integer | Puntaje asociado a la comparación de la biometría     |
| esValido         | Bool    | Si fue correcta la consulta y solicitud del ciudadano |
| fechaImagen      | String  | Fecha de registro de la imagen                        |
| fechaComparacion | String  | Fecha de comparación de la imagen con el usuario      |



### Ejemplo de implementación ###

```swift
#!swift
let guidProcesoConvenio = "guidProcesoConvenio"

ServiciosOlimpia.sharedInstance.consultAgreementProcess(guidAgreementProcess: guidProcesoConvenio) { response, error in
     //Implementación
}
```

[Home](Home)