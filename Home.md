# **ReconoSerSdk** #
```diff
- Nuevas Mejoras...
- **ReconoSERID SDK**  
- [Marca Blanca](Lector%20Biométrico)
- [Caja Negra](Lector%20Biométrico)
```

SDK para reconocimiento facial y escaneo en modo Anverso y Reverso para cédula de ciudadania. Contiene SDK nativo de iOS, ejemplo de integración y documentación.

## **Requerimientos** ##

* El SDK se puede implementar en iOS 13+ o superior
* Xcode 15.2
* Debe adicionar Firebase a su aplicación, si aun no lo ha hecho por favor revise la [documentación](https://firebase.google.com/docs/ios/setup)

### Pasos para la integración con CocoaPods ###

* Incluya las siguientes bibliotecas en su Podfile:

```
#!podfile
# Uncomment the next line to define a global platform for your project
platform :ios, '12.0'
source 'https://github.com/CocoaPods/Specs.git'

target 'YourReconoSerApp' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!
  
  # Pods for YourReconoSerApp
  pod 'ReconoSerSDK'
  ...
```

### Pasos para la integración en el proyecto ###

```swift
import UIKit
import Firebase
import ReconoSerSDK
...

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        FirebaseApp.configure()
        ReconoSerSDK.configure(guidAgreement: "Tu Guid Convenio aquí", dataConv: "XXX")
        return true
    }
```

## **Metodos** ##

### Para iniciar los procesos de escaneo ###

1. [Lector Biométrico](Lector%20Biométrico)
2. [Lector para Cédula de ciudadania](Lector%20Documento)
3. [Lector Barcode para Cédula de ciudadania](Lector%20Barcode)

### Para invocar servicios Olimpia ###

1. [Consultar convenio](Consultar%20Convenio)
2. [Enviar OTP](Enviar%20OTP)
3. [Validar OTP](Validar%20OTP)
4. [Guardar ciudadano](Guardar%20Ciudadano)
5. [Consultar ciudadano](Consultar%20Ciudadano)
6. [Guardar biometría](Guardar%20Biometría)
7. [Validar biometría](Validar%20Biometría)
8. [Solicitar preguntas demográficas](Solicitar%20Preguntas)
9. [Validar respuestas demográficas](Validar%20Respuestas)
10. [Guardar documento](Guardar%20Documento)
11. [Consultar Fuente](Guardar%20Log)
12. [Solicitud Proceso](Guardar%20Log)
13. [Obtener Proceso Ciudadano](Obtener%20Proceso%20Ciudadano)
14. [Finalizar Proceso](Finalizar%20Proceso)
15. [Guardar Fecha Logeo](Guardar%20Fecha%20Logeo)
16. [Traer Token](Traer%20Token)
17. [Guardar Log OCR Documento](Guardar%20Log%20OCR%20Documento)
18. [Guardar Log Barcode](Guardar%20Log%20Barcode)
19. [Validar Fuente](Validar%20Fuente)
20. [Guardar Log Resultados Movil](Guardar%20Log%20Resultados%20Movil)
21. [Comparar Rostros](CompararRostros)
22. [Obtener Proceso Ciudadano](Obtener%20Proceso%20Ciudadano)
23. [Consultar Ciudadano Documento](Consultar%20Ciudadano%20Documento)


## **Errores** ##
[Tabla de Errores](Codigos-Error)

```diff
- Proximamente Marca Blanca

```
Este apartado describe cómo customizar el SDK para ajustarse a la colorimetría y estilo visual de tu desarrollo. A través de las configuraciones disponibles, puedes adaptar las vistas y elementos visuales del SDK a los requerimientos específicos de tu aplicación.

## **Puntos que se pueden customizar por vista:** 
1. Cambio de color de botones primarios y secundarios por vista:
Permite personalizar los colores de los botones, tanto primarios como secundarios, de acuerdo con la vista actual.

2. Cambio de logo por vista:
Permite sustituir el logo por una imagen personalizada en cada vista.

3. Cambio de color de texto en mensajes por vista:
Puedes personalizar el color del texto en los mensajes de las vistas.

4. Cambio de tamaño de letra de los textos por vista:
Se puede ajustar el tamaño de la tipografía de los textos en cada vista del SDK.

## **Consideraciones a tener en cuenta:** 
* No se permite el cambio del tipo de fuente: El SDK usa fuentes predeterminadas y no permite modificarlas.
* No se permite cambiar el fondo de la Vista de Cámara: El fondo de la Vista de Cámara (tanto en documento como en facial) permanecerá blanco en todo momento.

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. desde la intancia del SDK llamar el metodo `customViews` el cual recibe un objeto de tipo `CustomViewsModel`
```swift
ReconoSerSDK.customViews(params: CustomViewsMoldel())
```
**el objeto `CustomViewsModel` recibe los siguentes parametros:**

>cada vista recibe los colores en formato `Hexadecimal` y los logos tipo `UIImage`**
* documentScannerView `(DocumentScannerView)`: Personalización de la vista del escáner de documentos.
* documentTutorialView `(DocumentTutorialView)`: Personalización de la vista del tutorial de documentos.
* documentPreviewView `(DocumentPreviewView)`: Personalización de la vista previa del documento.
* aTDPView `(ATDPView)`: Personalización de la vista ATDP.
* biometricTutorialView `(BiometricTutorialView)`: Personalización de la vista tutorial de biometría.
* biometricPreviewView `(BiometricPreviewView)`: Personalización de la vista previa biométrica.
* biometricReaderView `(BiometricReaderView)`: Personalización de la vista del lector biométrico.

>Advertencia:
>
>Los valores proporcionados en los parámetros pueden ser nil. En caso de que alguno de estos valores se pase como nil, se utilizará el valor por defecto establecido en el SDK. Además, las pantallas DocumentScannerView y BiometricReaderView mantendrán el fondo por defecto del SDK.

### **Implementación y ejemplo:**
```swift
ReconoSerSDK.customViews(
            params:CustomViewsMoldel(
                documentScannerView: 
                    CustomDocumentScannerView(
                    logo: UIImage(named: "logo"),
                    descriptionLabelTextColor: "#ffff00",
                    timerLabelTextColor: "#00FF00",
                    titleLabelTextColor: "#E81416"),
                
                documentTutorialView: 
                    CustomDocumentTutorialView(
                        logo: UIImage(named: "logo"),
                        titleLabelTextColor: "#E81416",
                        buttonTextColor: "#ffffff",
                        buttonColor: "#E81416"),
                
                documentPreviewView: 
                    CustomDocumentPreviewView(
                        logo: UIImage(named: "logo"),
                        titleLabelTextColor: "#E81416",
                        retryButtonTextColor: "#00FF00",
                        retryButtonColor: "#ffff00" ,
                        continueButtonTextColor: "#ffffff",
                        continueButtonColor: "#E81416"),
                
                biometricTutorialView: 
                    CustomBiometricTutorialView(
                        titleTextColor: "#E81416",
                        titleTextSize: 10,
                        requirementsTitleTextColor: "#ffff00",
                        continueButtonTextColor: "#ffffff",
                        continueButtonColor: "#E81416"),
                
                biometricPreviewView: 
                    CustomBiometricPreviewView(
                        titleLabelTextColor: "#E81416"),
                
                biometricReaderView: 
                    CustomBiometricReaderView(
                        logo: UIImage(named: "logo"),
                        infoLabelTextColor: "#00FF00",
                        infoLabelTextSize: 10))
        )

```

Éxitos!