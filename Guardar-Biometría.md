```diff
+ Nuevo Guardar Biometría - SDK 3.1.0
```       
# Guardar Biometría #

Método para guardar la información biométrica de un ciudadano.

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso a la instancia de los servicios de Olimpia y al método de `saveBiometric` el cual recibe un objeto de tipo `SaveBiometricRequest`
```swift
ServiciosOlimpia.sharedInstance.biometricService.saveBiometric(request: request)
```

## **Estructura del Request:**
**SaveBiometricRequest**
>Las imágenes(cercana, lejana) van en los parámetros, `value` y `biometricGesture` en el formato String Base64
```swift
    let agreementGuid: String
    let processGuid: String
    let citizenGuid: String
    let serviceId: Int
    let subType: String
    let value: String
    let format: String
    let additionalData: String
    let user: String
    let individualValidation: Bool
    let fileUploadOption: Bool
    let imageValidation: String
    let biometricGesture: String
    let formatGesture: String
    let originalBiometric: String
    let originalFormat: String
    let traceability: Traceability?
```
**Traceability**
>Este objeto no es obligatorio para realizar el llamado a `saveBiometric` correctamente.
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

## **Estructura del Response:**
**SaveBiometricResponse**
```swift
    public let bioGuid: String?
    public let spoofPrediction: String?
    public let spoofPredictionGesture: String?
    public let code: String?
    public let documentComparison: DocumentComparison?
    public let transactionResponse: TransactionResponse?
```

**DocumentComparison**
```swift
    public let frontCode: String
    public let backCode: String
    public let selfieScore: Int
    public let selfieComparison: Bool
    public let aniValidationPercentage: Int
    public let barcodeValidationPercentage: Int
    public let message: String
    public let backMessage: String
    public let frontValidation: Bool
    public let backValidation: Bool
    public let bioGuidFront: String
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
let request = SaveBiometricRequest(agreementGuid: data.agreementGuid,
                                            processGuid: data.processGuid ?? "",
                                            citizenGuid: data.citizen.citizenGuid ?? "",
                                            serviceId: 5,
                                            subType: "Frontal",
                                            value: biometric,
                                            format: "JPG_B64",
                                            additionalData: "",
                                            user: data.user,
                                            individualValidation: false,
                                            fileUploadOption: true,
                                            imageValidation: "",
                                            biometricGesture: biometricGesture,
                                            formatGesture: "JPG_B64",
                                            originalBiometric: "",
                                            originalFormat: "",
                                            traceability: traceability)

        do {
            let response = try await ServiciosOlimpia.sharedInstance.biometricService.saveBiometric(request: request)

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
- Anterior - Guardar Biometría - SDK <3.0.3
```

# Guardar Biometría #

Método para guardar la información biométrica de un ciudadano.

```
#!swift

func guardarBiometria(biometria:GuardarBiometriaIn, completionHandler: @escaping (GuardarBiometria?, ErrorEntransaccion?) -> ())

```

### **Proximamente nuevo Guardar Biometría** ###

```
#!swift

```

## Parámetros ##

Parámetro             | Tipo                 |  Requerido    |  Descripción
--------------------- | -------------------- | ------------- | -------------
 GuardarBiometriaIn   | GuardarBiometriaIn   | SI            | Objeto GuardarBiometriaIn
 completionHandler    | Callback             | SI            | Retorna un objeto "GuardarBiometria" o un objeto "ErrorEntransaccion"

# GuardarBiometriaIn #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidCiu              | String                |  Identificación único del ciudadano
 guidProcess         | String                |  Identificador único de convenio
 idServicio           | String                |  Id del servicio
 subtipo              | String                |  Diferencia el servicio
 valor                | String                |  Primera Imagen
 formato              | String                |  Tipo de formato de primera imagen
 biometriaGesto       | String                |  Segunda Imagen 
 formatoGesto         | String                |  Tipo de formato de segunda imagen
 datosAdi             | String                |  Datos adicionales
 usuario              | String                |  Usuario que guarda información
 guidConvenio   | String                | Identificador único de convenio 
 actualizar  | Bool            | default false no se actualiza la biometria. *true: se actualiza la biometria (re enrolamiento) 

# Subtipo #

# GuardarBiometria #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidBio              | String                |  Identificador único de biometría
 respuestaTransaccion | RespuestaTransaccion  |  Respuesta de la transacción  

# RespuestaTransaccion #

Modelo que almacena el código y descripción de un error

Parámetro             | Tipo               |  Requerido    |  Descripción
--------------------- | ------------------ | ------------- | -------------
 esExitosa            | Bool               | SI            | Estado de respuesta
 errorEntransaccion   | ErrorEntransaccion | SI            | Error de transacción

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error

### Ejemplo de implementación ###

```
#!swift
let guardarBiometriaData: GuardarBiometriaIn = YourGuardarBiometriaData

ServiciosOlimpia.sharedInstance.guardarBiometria(biometria: guardarBiometriaData, completionHandler:{(guardarBiometria, error) in
            
//Implementación ...

})
```

[Home](Home)