# **ReconoSerSdk** #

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

```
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

## **Marca Blanca** ##

En este apartado se podrá customizar el SDK de acuerdo a la colorimetría del desarrollo, los puntos que se pueden customizar son:

- Cambio de color boton primario y secundario por vista
- Cambio de color de los botones primarios y secundario por vista
- Cambio de logo por vista
- Cambio color de texto mensajes por vista
- Cambio tamaño de letra de los textos por vista

Consideraciones a tener en cuenta:
- No se permite cambio tipo de fuente
- No se permite cambio fondo de la VISTA DE CAMARA, se mantiene fondo blanco tanto en documento como en facial

Implementación y ejemplo:
```
ReconoSerSDK.customViews(
            params:CustomViewsMoldel(
                documentScannerView: 
                    CustomDocumentScannerView(
                    logo: UIUtilities.ImagesHelper.imageFor(name: "scotiabank"),
                    descriptionLabelTextColor: "#ffff00",
                    timerLabelTextColor: "#00FF00",
                    titleLabelTextColor: "#E81416"),
                
                documentTutorialView: 
                    CustomDocumentTutorialView(
                        logo: UIUtilities.ImagesHelper.imageFor(name: "scotiabank"),
                        titleLabelTextColor: "#E81416",
                        buttonTextColor: "#ffffff",
                        buttonColor: "#E81416"),
                
                documentPreviewView: 
                    CustomDocumentPreviewView(
                        logo: UIUtilities.ImagesHelper.imageFor(name: "scotiabank"),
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
                        logo: UIUtilities.ImagesHelper.imageFor(name: "scotiabank"),
                        infoLabelTextColor: "#00FF00",
                        infoLabelTextSize: 10))
        )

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

Éxitos!