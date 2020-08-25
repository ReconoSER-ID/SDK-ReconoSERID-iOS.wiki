# **ReconoSerSdk** #

SDK para reconocimiento facial y escaneo en modo Anverso y Reverso para cédula de ciudadania. Contiene SDK nativo de iOS, ejemplo de integración y documentación.

## **Requerimientos** ##

* El SDK se puede implementar en iOS 12 o superior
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
  pod 'ReconoSer'
  ...
```

### Pasos para la integración en el proyecto ###

```
//  AppDelegate.swift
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
11. [Guardar log error](Guardar%20Log)

## **Errores** ##
[Tabla de Errores](https://bitbucket.org/reconoser/sdkandroid/wiki/Codigos_Error)

Éxitos!