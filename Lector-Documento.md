```diff
+ Nueva Lector para Cédula de ciudadania - SDK 3.1.4
```        
Este apartado describe cómo se realiza el llamado del escaneo de Documento del SDK.

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso al método de `DocumentConfiguration` el cual cuenta con el método encadenado `startProcess` y este recibe una referencia del `UIViewController` principal.
```swift
DocumentConfiguration().startProcess(from: self) { (foto_reverso, foto_anverso, error) in
 // implementación
}
```

**Metodos encadenados de configuracion:**

Metodo           | Tipo                       |  Requerido    |  Descripción
------------------- | -------------------------- | ------------- | -------------
theme | [SDKTheme](/SDK-iOS/Marca-Blanca) | NO | Configuración de colores y logo del módulo de Documento.
mode | firstMode: DocumentReaderMode, lastMode: DocumentReaderMode| NO | Modo de inicio del escaneo se puede indicar por cual empezar (anverso o reverso)
processTime  | Int| NO | Tiempo de duración de la validación facial.
attempts | Int | NO | Numero de intentos para poder realizar una validación exitosa
enableView | String, isEnabled: Bool | NO | habilita el uso de las vistas auxiliares como tutorial, previsualización, resultado   
tutorialConfiguration | TutorialConfiguration | NO | Configuración de los textos de la vista de tutorial.
enableAccessibility | Bool |  NO | habilita la opción de Text To Speech sobre los textos de las vistas de Biometría.

>para el uso de enableView se utilizan las siguientes constantes para habilitar las vistas auxiliares de Tutorial, previsualización y resultado.
>* DocumentConfiguration.tutorial
>* DocumentConfiguration.preview
>* DocumentConfiguration.result

## **Respuesta Documento:**
**Tipos en el  callback de respuesta:**

las imágenes que devuelve el SDK son de tipo `UIImage?` y el error es de tipo `TransactionError`
### **TransactionError** ###

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 code           | String        | SI            | Código del error
 message | String        | SI            | Descripción del error
type | TransactionErrorType | SI | Tipo de Error

A continuación se menciona los códigos de error más comunes del SDK

## **Códigos de error** ##

Código           | Descripción        
---------------- | ------------
R_100 | No se pudo conectar con el servidor
R_101 | El convenio no se encuentra activo
R_102 | El servicio no se encuentra habilitado
R_103 | Se ha presentado un error desconocido
R_104 | No se pudo cargar la imagen
R_105 | No se pudo guardar la imagen
R_106 | No se pudo procesar la imagen  
R_107 | Se ha superado el número máximo de intentos
R_108 | Se ha excedido el tiempo de espera  
R_109 | El SDK no se encuentra configurado
R_114 | No existe similitud en la información procesada
R_115 | Se ha excedido el tiempo de espera para el escaneo del código de barras
R_116 | No se ha detectado el código de barras
R_118 | No se han otorgado los permisos de la cámara
R_119 | La cámara no se encuentra disponible
R_120 | Se ha presentado un error en la cámara
R_121 | La operación ha sido cancelada por el usuario


### **Ejemplo de implementación** ###

```swift
DocumentConfiguration()
                    .theme(documentTheme)
                    .mode(firstMode: DocumentReaderMode.front, lastMode: DocumentReaderMode.back)
                    .processTime(processTime)
                    .attempts(attempts)
                    .initialTime(initialTime)
                    .tutorialConfiguration(tutConfig)
                    .enableView(DocumentConfiguration.tutorial, isEnabled: true)
                    .enableView(DocumentConfiguration.preview, isEnabled: true)
                    .enableView(DocumentConfiguration.result, isEnabled: true)
                    .enableAccessibility(true)
                    .startProcess(from: self) { backImage, frontImage, error in
// Su implementacion
}
```

```diff
- Anterior - Lector para Cédula de ciudadania - SDK <3.0.3
```

# **Lector para Cédula de ciudadania** #

## **Parámetros** ##

Parámetro           | Tipo                    |  Requerido    |  Descripción
------------------- | ----------------------- | ------------- | -------------
 guidAgreement      | String                  | SI            | Identificador único de convenio
 dataConv           | String                  | SI            | Datos adicionales
 guidCitizen        | String                  | SI            | Identificador único de ciudadano
 delegate           | DocumentReaderDelegate  | SI            | DocumentReaderDelegate
 mode               | DocumentReaderMode      | SI            | DocumentReaderMode
 completionHandler  | Callback                | SI            | Retorna un DocumentReaderViewController y ErrorEntransaccion

### **DocumentReaderViewController** ###

Controlador que permite extraer el OCR del documento de identidad

### **DocumentReaderMode** ###

Modo de escaneo del documento

Caso               | Descripción         
------------------ | ------------- 
 front             | Anverso       
 back              | Reverso        

### **ErrorEntransaccion** ###

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error


## **Tipos de error** ##

Código           | Descripción         
---------------- | ------------- 
 R_101           | No esta activo el convenio
 R_102           | El convenio no tiene habilitado este servicio        
 R_103           | Error del servidor 
 R_105           | Error al guardar la imagen 
 R_106           | No se pudo procesar la imagen

### **Ejemplo de implementación** ###

```
#!swift

let documentReader:DocumentReader = DocumentReader()
 documentReader.getDocumentReaderViewController(guidAgreement: YourGuidAgreement, dataConv: YourDataConv, guidCitizen: YourGuidCitizen, delegate: YourDelegate, mode: YourMode, completionHandler: {(documentReaderViewController, error) in
            
            if (error != nil) {
                //Implementación en caso de error
                return
            }
            
            documentReaderViewController?.modalPresentationStyle = .overFullScreen //For iOS 13
            self.present(documentReaderViewController!, animated:false, completion: nil)
        })
```

### **DocumentReaderDelegate** ###

Protocolo que retorna la foto del documento de acuerdo al "DocumentReaderMode" proporcionado, en un objeto UIImage y un Data

En el parámetro result retorna el OCR del documento de acuerdo al "DocumentReaderMode" proporcionado.

```
#!swift

func onScanDocument(_ image: UIImage?, imageData: Data?, mode: DocumentReaderMode, result: String?, error: ErrorEntransaccion?)
func onCloseDocumentReader(view: UIViewController)

```

### **Ejemplo de implementación** ###

```
#!swift

extension YourViewController: DocumentReaderDelegate {
    func onCloseDocumentReader(view: UIViewController) {
        //Implementación ...
    }

    func onScanDocument(_ image: UIImage?, imageData: Data?, mode: DocumentReaderMode, result: String?, error: ErrorEntransaccion?) {
        //Implementación ...
    }
}
```

![documento.jpg](https://bitbucket.org/repo/xXM7XbG/images/836902937-documento.jpg)

[Atrás](Lector%20Biométrico) | [Lector Barcode para Cédula de ciudadania](Lector%20Barcode)