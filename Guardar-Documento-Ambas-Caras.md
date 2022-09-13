# Guardar Documento Ambas Caras #

Método para guardar la información del documento, donde se almacenan ambas caras del documento

```swift
#!swift

public func saveDocumentBothSides(request: DocumentRequest, completionHandler: @escaping (DocumentBothSidesResponse?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

| Parámetro                   | Tipo   | Requerido | Descripción                                                  |
| --------------------------- | ------ | --------- | ------------------------------------------------------------ |
| DocumentRequest             | Object | SI        | Objeto que contiene los datos del almacenamiento del documento |
| CallbackDocumentoAmbasCaras | Object | SI        | Retorna un DocumentBothSidesResponse y ErrorEntransaccion    |


# Parámetros DocumentRequest #

| Parámetro           | Tipo   | Requerido | Descripción                                                  |
| ------------------- | ------ | --------- | ------------------------------------------------------------ |
| guidProcesoConvenio | String | SI        | dentificador del proceso                                     |
| guidCiu             | String | SI        | Identificador del ciudadano creado                           |
| anverso             | Object | SI        | Información asociada al anverso del documento                |
| reverso             | Object | SI        | Información asociada al reverso del documento                |
| datosAdi            | String | SI        | Tipo de documento a almacenar ( CC, CE, TI, etc)             |
| usuario             | String | SI        | Nombre del asesor que se entregó con las credenciales del convenio |
| trazabilidad        | Object | Opcional  | Trazabilidad del dispositivo que envía la información (opcional) |
| logsOcrbarcode      | Object | SI        | Logs asociados al anverso, reverso y barcode del documento   |

# Parámetros Anverso #

| Parámetro | Tipo   | Requerido | Descripción                           |
| --------- | ------ | --------- | ------------------------------------- |
| formato   | String | SI        | Tipo de formato de imagen (JPG o PNG) |
| valor     | String | SI        | Datos biométricos Base64              |

# Parámetros Reverso #

| Parámetro | Tipo   | Requerido | Descripción                           |
| --------- | ------ | --------- | ------------------------------------- |
| formato   | String | SI        | Tipo de formato de imagen (JPG o PNG) |
| valor     | String | SI        | Datos biométricos Base64              |

# Parámetros  Trazabilidad #

| Parámetro        | Tipo   | Requerido | Descripción                                              |
| ---------------- | ------ | --------- | -------------------------------------------------------- |
| tiempo           | Int    | NO        | No aplica, enviar en '0'                                 |
| ip               | String | NO        | Dirección ip pública, de la cual proviene el la petición |
| resolución       | String | NO        | Resolución de la pantalla del dispositivo móvil          |
| navegador        | String | NO        | No aplica, enviar ""                                     |
| versionNavegador | String | NO        | No aplica, enviar ""                                     |
| device           | String | NO        | Enviar la palabra "iOS"                                  |
| userAgent        | String | NO        | No aplica, enviar ""                                     |

# Parámetros  LogsOcrBarcode #

| Parámetro        | Tipo   | Requerido | Descripción                                |
| ---------------- | ------ | --------- | ------------------------------------------ |
| logOcrAnverso    | Object | SI        | Los asociados al OCR anverso del documento |
| logOcrReverso    | Object | SI        | Los asociados al OCR reverso del documento |
| logBarcodeReader | Object | SI        | Los asociados al OCR barcode del documento |



# Parámetros  LogOcrItem (Anverso/Reverso) #

| Parámetro          | Tipo   | Requerido | Descripción                                      |
| ------------------ | ------ | --------- | ------------------------------------------------ |
| ciudadanoGuid      | String | SI        | Identificador del ciudadano                      |
| numeroDocumento    | String | SI        | Tipo de documento a almacenar ( CC, CE, TI, etc) |
| primerNombre       | String | SI        | Primer nombre del solicitante                    |
| segundoNombre      | String | SI        | Segundo nombre del solicitante                   |
| primerApellido     | String | SI        | Primer apellido del solicitante                  |
| segundoApellido    | String | SI        | Segundo apellido del solicitante                 |
| sexo               | String | SI        | Genero del solicitante                           |
| rh                 | String | SI        | RH del solicitante                               |
| fechaNacimiento    | String | SI        | Fecha de nacimiento del solicitante              |
| fechaExpedicionDoc | String | SI        | Fecha de expedición del documento                |
| idAnversoReverso   | Int    | SI        | id del anvero-reverso del documento              |
| estadoOcr          | Int    | SI        | estado del OCR del documento                     |
| estadoBarcode      | Int    | SI        | estado del barcode del documento                 |

# Parámetros  LogBarcodeReader #

| Parámetro          | Tipo   | Requerido | Descripción                                                  |
| ------------------ | ------ | --------- | ------------------------------------------------------------ |
| id                 | Int    | SI        | Identificador del proceso                                    |
| ciudadanoId        | Int    | SI        | Identificador del proceso                                    |
| numeroDocumento    | String | SI        | Es el número de documento del solicitante                    |
| primerNombre       | String | SI        | Primer nombre del solicitante                                |
| segundoNombre      | String | SI        | Segundo nombre del solicitante                               |
| primerApellido     | String | SI        | Primer apellido del solicitante                              |
| segundoApellido    | String | SI        | Segundo apellido del solicitante                             |
| sexo               | String | SI        | Genero del solicitante                                       |
| rh                 | String | SI        | RH del solicitante                                           |
| fechaNacimiento    | String | SI        | Fecha de nacimiento del solicitante                          |
| fechaExpedicionDoc | String | SI        | Fecha de expedición del documento                            |
| biometriaGuid      | String | SI        | Identificador único de biometría (se puede obtener en el response de guardarBiometria) |
| procesoConvenioId  | Int    | SI        | No aplica, enviar en '0'                                     |
| provider           | Int    | SI        | No aplica, enviar en '0'                                     |
| createdAt          | String | SI        | Fecha de creación del servicio (Formato YYYY-MM-DD)          |
| updateAt           | String | SI        | Fecha de actaulización del servicio (Formato YYYY-MM-DD)     |

# Parámetros  DocumentBothSidesResponse #

| Parámetro  | Tipo   | Descripción                                |
| ---------- | ------ | ------------------------------------------ |
| guidBioAnv | String | Identificador del documento Anverso        |
| guidBioRev | String | Identificador del documento Reverso        |
| anvExitoso | Bool   | Validación exitosa del Anverso             |
| revExitoso | Bool   | Validación exitosa del Reverso             |
| anvMensaje | String | Mensaje de la validación del Anverso       |
| revMensaje | String | Mensaje de la validación del Reverso       |
| esExitosa  | Bool   | Campo donde se confirma si es exitosa o no |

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

### Ejemplo de implementación ###

```swift
#!swift
        let anverso = Anverso(valor: "valor", formato: "formato")
        let reverso = Reverso(valor: "valor", formato: "formato")
        
        let logOcrAnverso = LogOcrItem(ciudadanoGuid: "ciudadanoGuid",
                                       numeroDocumento: "numeroDocumento",
                                       tipoDocumento: "tipoDocumento",
                                       primerNombre: "primerNombre",
                                       segundoNombre: "segundoNombre",
                                       primerApellido: "primerApellido",
                                       segundoApellido: "segundoApellido",
                                       sexo: "sexo",
                                       rh: "rh",
                                       fechaNacimiento: "fechaNacimiento",
                                       fechaExpedicionDoc: "fechaExpedicionDoc",
                                       idAnversoReverso: 0,
                                       estadoOcr: 0,
                                       estadoBarcode: 0)
        
        let logOcrReverso = LogOcrItem(ciudadanoGuid: "ciudadanoGuid",
                                       numeroDocumento: "numeroDocumento",
                                       tipoDocumento: "tipoDocumento",
                                       primerNombre: "primerNombre",
                                       segundoNombre: "segundoNombre",
                                       primerApellido: "primerApellido",
                                       segundoApellido: "segundoApellido",
                                       sexo: "sexo",
                                       rh: "rh",
                                       fechaNacimiento: "fechaNacimiento",
                                       fechaExpedicionDoc: "fechaExpedicionDoc",
                                       idAnversoReverso: 0,
                                       estadoOcr: 0,
                                       estadoBarcode: 0)
        
        let logBarcodeReader = LogBarcodeReader(id: 0,
                                                ciudadanoId: 0,
                                                numeroDocumento: "numeroDocumento",
                                                primerNombre: "primerNombre",
                                                segundoNombre: "segundoNombre",
                                                primerApellido: "primerApellido",
                                                segundoApellido: "segundoApellido",
                                                sexo: "sexo",
                                                rh: "rh",
                                                fechaNacimiento: "fechaNacimiento",
                                                fechaExpedicionDoc: "fechaExpedicionDoc",
                                                biometriaGuid: "biometriaGuid",
                                                procesoConvenioId: 0,
                                                provider: 0,
                                                createdAt: "createdAt",
                                                updatedAt: "updateAt")
        
        let logsOcrBarcode = LogsOcrBarcode(logOcrAnverso: logOcrAnverso, logOcrReverso: logOcrReverso, logBarcodeReader: logBarcodeReader)
    
        let request = DocumentRequest(guidProcesoConvenio: "guidProcesoConvenio",
                                               guidCiu: "guidCiu",
                                               anverso: anverso,
                                               reverso: reverso,
                                               datosAdi: "datosAdi",
                                               usuario: "usuario",
                                               trazabilidad: nil,
                                               logsOcrbarcode: logsOcrBarcode)
        
        ServiciosOlimpia.sharedInstance.saveDocumentBothSides(request: request) { response, error in
            //Implementación
        }
```

[Home](Home)