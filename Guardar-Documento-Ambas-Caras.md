```diff
+ Nuevo guardar documento ambas caras - SDK 3.1.0
```       
# Guardar Documento Ambas Caras #

Método para guardar el documento de un ciudadano.

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso a la instancia de los servicios de Olimpia y al método de `saveDocumentBothSides` el cual recibe un objeto de tipo `SaveDocumentBothSidesRequest`
```swift
ServiciosOlimpia.sharedInstance.documentService.saveDocumentBothSides(request: request)
```

## **Estructura del Request:**
**SaveDocumentBothSidesRequest**
```swift
    public let agreementGuid: String
    public let processGuid: String
    public let citizenGuid: String
    public let additionalData: String
    public let front: DocumentMode 
    public let back: DocumentMode
    public let user: String
    public let traceability: Traceability?
    public let logsOcrBarcode: LogsOcrBarcode?
    public let specialConfiguration: [String]
```

**DocumentMode**
```swift
    public let value: String
    public let format: String
```

**Traceability**
>Este objeto no es obligatorio para realizar el llamado a `validateBiometric` correctamente.
```swift
    public let time: Int
    public let ip: String
    public let resolution: String
    public let browser: String
    public let cameraResolution: String
    public let browserVersion: String
    public let device: String
    public let userAgent: String
    public let longitude: String
    public let latitude: String
    public let language: String
    public let city: String
    public let country: String
    public let postalCode: String
    public let subdivision: String
    public let error: String
    public let camera: String
    public let numDoc: String
    public let processGuid: String
```
**LogsOcrBarcode**
```swift
    public let logOcrFront: LogOcr
    public let logOcrBack: LogOcr
    public let logBarcodeReader: LogBarcodeReader
```
**LogOcr**
```swift
    public let citizenGuid: String
    public let processGuid: String
    public let documentNumber: String
    public let documentType: String
    public let firstName: String
    public let secondName: String
    public let firstLastName: String
    public let secondLastName: String
    public let gender: String
    public let rh: String
    public let birthDate: String
    public let expeditionDate: String
    public let frontBackId: Int
    public let ocrState: Int
    public let barcodeState: Int
```
**LogBarcodeReader**
```swift
    public let id: Int
    public let citizenId: Int
    public let documentNumber: String
    public let documentTypeId: Int
    public let firstName: String
    public let secondName: String
    public let firstLastName: String
    public let secondLastName: String
    public let gender: String
    public let rh: String
    public let birthDate: String
    public let expeditionDate: String
    public let biometricGuid: String
    public let processId: Int
    public let provider: Int
```

## **Estructura del Response:**
**SaveDocumentBothSidesResponse**
```swift
    public let biometricFrontGuid: String?
    public let biometricBackGuid: String?
    public let frontSuccess: Bool?
    public let backSuccess: Bool?
    public let frontMessage: String?
    public let backMessage: String?
    public let transactionResponse: TransactionResponse?
```
**TransactionResponse**
```swift
    public let isSuccessful: Bool
    public let errorInTransaction: [ErrorInTransaction]?
```

**ErrorInTransaction**
```swift
    public let code: String
    public let description: String
    public let englishDescription: String?
```

## **Ejemplo de Implementación:**
```swift
let request = SaveDocumentBothSidesRequest(agreementGuid: data.agreementGuid,
                                                   processGuid: data.processGuid ?? "",
                                                   citizenGuid: data.citizen.citizenGuid ?? "",
                                                   additionalData: "CC",
                                                   front: DocumentMode(value: documentFrontImage, format: "JPG_BASE64"),
                                                   back: DocumentMode(value: documentBackImage, format: "JPG_BASE64"),
                                                   user: data.user,
                                                   traceability: traceability,
                                                   logsOcrBarcode: nil,
                                                   specialConfiguration: [])
        
        
        do {
            let response = try await ServiciosOlimpia.sharedInstance.documentService.saveDocumentBothSides(request: request)
            
            if let error = response.error {
                // implementación
                return
            }
            
            guard let response = response.data else {
                // implementación
                return
            }
            
        } catch {
            // implementación
        }
```

[Home](Home)

```diff
- Anterior - Guardar Documento Ambas Caras - SDK <3.0.3
```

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

| Parámetro  | Tipo   | Descripción                                                  |
| ---------- | ------ | ------------------------------------------------------------ |
| datos      | Object | Objeto que contiene la información resumida del almacenamiento de los documentos |
| guidBioAnv | String | Identificador del documento Anverso                          |
| guidBioRev | String | Identificador del documento Reverso                          |
| anvExitoso | Bool   | Validación exitosa del Anverso                               |
| revExitoso | Bool   | Validación exitosa del Reverso                               |
| anvMensaje | String | Mensaje de la validación del Anverso                         |
| revMensaje | String | Mensaje de la validación del Reverso                         |
| esExitosa  | Bool   | Campo donde se confirma si es exitosa o no                   |

# Parámetros Datos

| Parámetro   | Tipo     | Descripción                                                  |
| ----------- | -------- | ------------------------------------------------------------ |
| Data        | Object   | Objeto que contiene la solicitud del ciudadano               |
| OcrList     | [Object] | Objeto que contiene una información listada del OCR del documento |
| BarcodeList | [Object] | Objeto que contiene una información listada del Barcode del documento (si lo tiene) |
| MrzList     | [Object] | Objeto que contiene una información listada del MRZ del documento (si lo tiene) |

# Parámetros Data

| Parámetro          | Tipo    | Descripción                                               |
| ------------------ | ------- | --------------------------------------------------------- |
| documentTypeDesc   | String  | Descripción del tipo de documento                         |
| documentType       | String  | Tipo de documento almacenado ( CC, CE, TI, etc)           |
| class              | String  | Clase de documento almacenado ( CC, CE, TI, etc)          |
| subTipo            | String  | Subtipo de documento almacenado                           |
| numeroDocumento    | String  | Número de documento almacenado del ciudadano              |
| primerNombre       | String  | Primer nombre del solicitante                             |
| segundoNombre      | String  | Segundo nombre del solicitante                            |
| primerApellido     | String  | Primer apellido del solicitante                           |
| segundoApellido    | String  | Segundo apellido del solicitante                          |
| nombreCompleto     | String  | Nombre completo del solicitante                           |
| sexo               | String  | Genero del solicitante                                    |
| rh                 | String  | RH del solicitante                                        |
| lugarNacimiento    | String  | Lugar de nacimiento del solicitante                       |
| isoCode            | String  | Código ISO del documento (sí aplica)                      |
| mrzCode            | String  | Código MRZ del documento (sí aplica)                      |
| edad               | Integer | País de referencia del número de teléfono del solicitante |
| país               | String  | Edad del solicitante                                      |
| numeroPersonal     | String  | Número personal del solicitante                           |
| claveElector       | String  | Clave elector del solicitante (sí aplica)                 |
| ocrNumber          | String  | Número del OCR del documento del solicitante (sí aplica)  |
| codigoCic          | String  | Código del cliente asociado del ciudadano creado          |
| numeroEmision      | String  | Número de emisión del la solicitud                        |
| fechaDeRegistro    | String  | Fecha de registro de la emisión                           |
| fechaNacimiento    | String  | Fecha de nacimiento del solicitante                       |
| fechaExpedicionDoc | String  | Fecha de expedición del documento                         |
| fechaExpiracionDoc | String  | Fecha de expiración del documento (sí aplica)             |

# Parámetros OcrList

| Parámetro    | Tipo   | Descripción                                     |
| ------------ | ------ | ----------------------------------------------- |
| idType       | String | Tipo de documento almacenado ( CC, CE, TI, etc) |
| documentType | String | Descripción del tipo de documento               |
| valor        | String | Valor del OCR                                   |

# Parámetros BarcodeList

| Parámetro    | Tipo   | Descripción                                     |
| ------------ | ------ | ----------------------------------------------- |
| idType       | String | Tipo de documento almacenado ( CC, CE, TI, etc) |
| documentType | String | Descripción del tipo de documento               |
| valor        | String | Valor del BarcodeList                           |

# Parámetros MrzList

| Parámetro    | Tipo   | Descripción                                     |
| ------------ | ------ | ----------------------------------------------- |
| idType       | String | Tipo de documento almacenado ( CC, CE, TI, etc) |
| documentType | String | Descripción del tipo de documento               |
| valor        | String | Valor del MrzList                               |

# Parámetros  ErrorEntransaccion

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
        
	if let logsOcrBarcode = documentReaderViewController?.getLogOcrBarcode(biometricsGuid: guidBio) {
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
        }
        
```

[Home](Home)