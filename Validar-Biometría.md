```diff
+ Nuevo Validar Biometría - SDK 3.1.0
```       
# Guardar Biometría #

Método para validar la información biométrica de un ciudadano.

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso a la instancia de los servicios de Olimpia y al método de `validateBiometric` el cual recibe un objeto de tipo `ValidateBiometricRequest`
```swift
ServiciosOlimpia.sharedInstance.biometricService.validateBiometric(request: request)
```
## **Estructura del Request:**
**ValidateBiometricRequest**
>Las imágenes(cercana, lejana) van en los parámetros, `biometric` y `biometricGesture` en el formato String Base64
```swift
    public let citizenGuid: String
    public let processGuid: String
    public let serviceId: Int
    public let subType: String
    public let biometric: String
    public let format: String
    public let biometricGesture: String
    public let formatGesture: String
    public let originalBiometric: String
    public let originalFormat: String
    public let additionalData: String
    public let fileUploadOption: Bool
    public let codeParameter: String
    public let traceability: Traceability?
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

## **Estructura del Response:**

**ValidateBiometricResponse**
```swift
    public let faceRiskDetected: Bool
    public let spoofDetected: Bool
    public let isValid: Bool
    public let result: String?
    public let score: Double
    public let scoreFaceDocument: Int?
    public let faceDocumentComparison: Bool?
    public let attempts: Int
    public let processCode: String?
    public let spoofPrediction: String
    public let spoofPredictionGesture: String?
    public let code: String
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
let request = ValidateBiometricRequest(citizenGuid: data.citizen.citizenGuid ?? "",
                                               processGuid: data.processGuid ?? "",
                                               serviceId: 5,
                                               subType: "",
                                               biometric: biometric,
                                               format: "JPG_B64",
                                               biometricGesture: biometricGesture,
                                               formatGesture: "JPG_B64",
                                               originalBiometric: "",
                                               originalFormat: "",
                                               additionalData: "",
                                               fileUploadOption: false,
                                               codeParameter: "",
                                               traceability: traceability)

        
        do {
            let response = try await ServiciosOlimpia.sharedInstance.biometricService.validateBiometric(request: request)
            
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
- Anterior - Validar Biometría - SDK <3.0.3
```

# Validar Biometría #

Método que valida la autenticidad de una biometría vs la que esta guardada en la base de datos.

```
#!swift

func validarBiometria(validarBiometria:ValidarBiometriaIn, completionHandler: @escaping (ValidarBiometria?, ErrorEntransaccion?) -> ())

```
```diff
- Próximamente nuevo Validar Biometría
```

```
#!swift

```

## Parámetros ##

Parámetro             | Tipo                 |  Requerido    |  Descripción
--------------------- | -------------------- | ------------- | -------------
 ValidarBiometriaIn   | ValidarBiometriaIn   | SI            | Objeto ValidarBiometriaIn
 completionHandler    | Callback             | SI            | Retorna un objeto "ValidarBiometria" o un objeto "ErrorEntransaccion"

# ValidarBiometriaIn #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 guidCiu              | String                |  Identificación único del ciudadano
 idServicio           | String                |  Id del servicio
 biometria            | String                |  Primera Imagen
 formato              | String                |  Tipo de formato de primera imagen
 biometriaGesto       | String                |  Segunda Imagen 
 formatoGesto         | String                |  Tipo de formato de segunda imagen
 subTipo              | String                |  Subtipo asociado al tipo de biometria a validar 

# Subtipo #

# ValidarBiometria #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 esValido             | Bool                  |  Es la aceptación o no de la validación
 score                | String                |  Es el puntaje máximo según la validación
 intentos             | Int                   |  Cantidad de intentos del ciudadano
 resultado            | String                |  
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
let biometricData: ValidarBiometriaIn = YourValidarBiometriaIn

ServiciosOlimpia.sharedInstance.validarBiometria(validarBiometria: biometricData, completionHandler:{(validarBiometria, error) in
            
//Implementación ...

})
```

[Home](Home)