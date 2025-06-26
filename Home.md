# **ReconoSerSdk** #
```diff
+ Nuevas Mejoras...
+ **ReconoSERID SDK**  
```
- [Marca Blanca](Marca%20Blanca)
- [Caja Negra y Parametrización](Caja%20Negra%20y%20Parametrizacion)
- [Accesibilidad Audio]()

SDK para reconocimiento facial y escaneo en modo Anverso y Reverso para cédula de ciudadania. Contiene SDK nativo de iOS, ejemplo de integración y documentación.

![](https://private-user-images.githubusercontent.com/59934546/458943321-c0937d91-6fe8-4b71-b39e-dfd18d0cdfc7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTA5MzcyNjMsIm5iZiI6MTc1MDkzNjk2MywicGF0aCI6Ii81OTkzNDU0Ni80NTg5NDMzMjEtYzA5MzdkOTEtNmZlOC00YjcxLWIzOWUtZGZkMThkMGNkZmM3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA2MjYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNjI2VDExMjI0M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWI1NjQ0MThkMzJmODJiY2E1OWQ3N2M1MmQ4NWM3NjNlZTY5ZjYzZWIzNWNlMWFlZDExODdkMTM1NDlmNmRjY2YmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.l95hNh-aiQS1HCcUL4oVoHy_OHZ88baVzenqpou4Qb8)


## **Requerimientos** ##


```diff
* El SDK se puede implementar en iOS 13+ o superior
+ Nueva version SDK iOS 
+ Xcode 16.4
+ Nueva Version 3.1.0
```

```diff
* El SDK se puede implementar en iOS 13+ o superior
- Anterior version SDK iOS 
- Xcode 16.2
- Anterior Version 3.0.1
```

```diff
* El SDK se puede implementar en iOS 13+ o superior
- Xcode 15.2
- Anterior Version 2.1.83
```

* Debe adicionar Firebase a su aplicación, si aun no lo ha hecho por favor revise la [documentación](https://firebase.google.com/docs/ios/setup)
* Debe adiciona la libreria pod 'WXImageCompress' y pod 'TensorFlowLiteSwift'


### Pasos para la integración con CocoaPods ###

* Incluya las siguientes bibliotecas en su Podfile:

```
#!podfile
# Uncomment the next line to define a global platform for your project
platform :ios, '13.0'
source 'https://github.com/CocoaPods/Specs.git'

target 'YourApp' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!
  
  # Pods for YourApp
  pod 'ReconoSerSDK'
  pod 'WXImageCompress'
  pod 'TensorFlowLiteSwift'
  ...
```

### Pasos para la integración en el proyecto ###


import UIKit
import Firebase
import ReconoSerSDK


func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        FirebaseApp.configure()
```diff
+ Nueva - SDK 3.1.0
```
        ReconoSerSDK.shared.configure(guidAgreement: "Tu Guid Convenio aquí", user: "xxxx", password: "yyyy")
        ReconoSerSDK.shared.configureEnv(environment: .dev)
```diff
- Anterior - SDK <3.0.3
```
        ReconoSerSDK.configure(guidAgreement: "Tu Guid Convenio aquí", dataConv: "XXX")
        ReconoSerSDK.configureEnv(environment: .dev)
        return true
    }


## **Metodos** ##

### Para iniciar los procesos de escaneo ###

1. [Lector Biométrico](Lector%20Biométrico)
2. [Lector para Cédula de ciudadania](Lector%20Documento)
3. [Lector Barcode para Cédula de ciudadania](Lector%20Barcode)
4. **[Marca Blanca](Marca%20Blanca)**
5. **[Caja Negra y Parametrización](Caja%20Negra%20y%20Parametrizacion)**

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