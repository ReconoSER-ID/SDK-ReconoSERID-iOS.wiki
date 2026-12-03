# **ReconoSerSdk** #
```diff
+ Nuevas Mejoras...
+ **ReconoSERID SDK**  
```
- [Marca Blanca](Marca%20Blanca)
- [BlackBox y Parametrización](BlackBox%20y%20Parametrizacion)
- [Accesibilidad Audio]()

SDK para reconocimiento facial y escaneo en modo Anverso y Reverso para cédula de ciudadania. Contiene SDK nativo de iOS, ejemplo de integración y documentación.

####  EL SDK permite permite el transito de la información de manera segura (cifrada) por medio de activación parametrizacion canal seguro en el convenio, el SDK permite integración con tecnologías hibrídas y nativas como por ejemplo: React Native, Flutter, Ionic y nativas Swift y Kotlin.

![](https://private-user-images.githubusercontent.com/59934546/467185114-fc389c64-59ac-427f-bcaf-cd1429780016.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTI3MDIzODQsIm5iZiI6MTc1MjcwMjA4NCwicGF0aCI6Ii81OTkzNDU0Ni80NjcxODUxMTQtZmMzODljNjQtNTlhYy00MjdmLWJjYWYtY2QxNDI5NzgwMDE2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA3MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNzE2VDIxNDEyNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWU5MWQ5N2VhOTI1MThhYjc2YTkyNzYzN2E4YTkyMmE3ZjM2YjA1Yzc1ZTE3Yjk1ZDU3NDkzYzllNThjNmRkMDcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.sbe1ZY3xe1M2lauBMLhxglKP8bPrmAnCdgv9jkOtCfo)


## **Requerimientos** ##
```diff
* El SDK se puede implementar en iOS 15+ o superior
+ Nueva version SDK iOS 
+ Xcode 26.6
+ Nueva Version 3.3.12
```

```diff
* El SDK se puede implementar en iOS 15+ o superior
- Nueva version SDK iOS 
- Xcode 26.6
- Nueva Version 3.3.0
```

```diff
* El SDK se puede implementar en iOS 15+ o superior
- Anterior version SDK iOS 
- Xcode 26.1.1
- Nueva Version 3.1.8
```

```diff
* El SDK se puede implementar en iOS 13+ o superior
- Anterior version SDK iOS 
- Xcode 16.4
- Nueva Version 3.1.4
```

```diff
* El SDK se puede implementar en iOS 13+ o superior
- Anterior version SDK iOS 
- Xcode 16.3
- Anterior Version 3.1.0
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
```diff
+ Nueva - SDK 3.3.12
```
```diff
target 'YourReconoSerApp' do
  use_frameworks!
  
# Pods for YourReconoSerApp
	 pod 'ReconoSerSDK'
   pod 'lottie-ios'
   pod 'MarkdownView'
   pod 'SwiftyJSON'
   pod 'Alamofire'
   pod 'ffmpeg-kit-ios'
   pod 'TensorFlowLiteSwift'
   pod 'PocketSVG'
   
	post_install do |installer|
  begin
    reconoser_bundle = File.join(__dir__, 'Pods/ReconoSerSDK/ReconoSerSDK.bundle')
    Dir.glob(File.join(__dir__, 'Pods/ReconoSerSDK/ReconoSerSDK.xcframework/*/ReconoSerSDK.framework')).each do |framework_path|
      destination = File.join(framework_path, 'ReconoSerSDK.bundle')
      FileUtils.rm_rf(destination)
      FileUtils.cp_r(reconoser_bundle, destination)
    end

    Dir.glob(File.join(__dir__, 'Pods/ReconoSerSDK/**/*.swiftinterface')).each do |interface_path|
      interface = File.read(interface_path)
      patched_interface = interface.gsub(/\bReconoSerSDK\./, '')
      File.write(interface_path, patched_interface) if patched_interface != interface
    end
  rescue => e
    puts "[ReconoSerSDK patch] ERROR: #{e.class} #{e.message}"
    puts e.backtrace.first(10).join("\n")
  end

  excluded_from_distribution = [
    'TensorFlowLiteSwift',
    'TensorFlowLiteC',
    'TensorFlowLiteSwift_Core',
    'Core'
  ]

  installer.generated_projects.each do |project|
    project.targets.each do |target|
      target.build_configurations.each do |config|
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '16.0'
        config.build_settings['BUILD_LIBRARY_FOR_DISTRIBUTION'] =
          excluded_from_distribution.include?(target.name) ? 'NO' : 'YES'
      end
    end
  end

  installer.aggregate_targets.map(&:user_project).compact.uniq.each do |project|
    project.targets.each do |target|
      target.build_configurations.each do |config|
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '16.0'
      end
    end
    project.save
  end
end

```
### Dependencias

Estas son las dependencias del SDK por favor revisar si en su proyecto cuenta con alguna de ellas y asegurarse que estas estén mínimo en las siguientes versiones:

**Directas (podspec):**

- GoogleMLKit/FaceDetection (9.0.0)
- GoogleMLKit/TextRecognition (9.0.0)
- GoogleMLKit/BarcodeScanning (9.0.0)
- GoogleMLKit/ObjectDetection (9.0.0)
- ZXingObjC (3.6.9)
- Alamofire (5.12.0)
- WXImageCompress (0.1.3)
- TensorFlowLiteSwift (2.17.0)
- lottie-ios (4.4.3)
- ffmpeg-kit-ios (6.0.0)
- PocketSVG (2.7.3)

**Transitivas:**

- MLKitCommon (14.0.0)
- MLKitVision (10.0.0)
- MLKitBarcodeScanning (8.0.0)
- MLKitFaceDetection (8.0.0)
- MLKitObjectDetection (8.0.0)
- MLKitObjectDetectionCommon (10.0.0)
- MLKitImageLabelingCommon (10.0.0)
- MLKitVisionKit (11.0.0)
- MLKitTextRecognition (7.0.0)
- MLKitTextRecognitionCommon (6.0.0)
- MLImage (1.0.0-beta8)
- GoogleDataTransport (10.1.1)
- GoogleUtilities (8.1.3)
- GoogleToolboxForMac (4.2.1)
- GTMSessionFetcher (3.5.0)
- nanopb (3.30910.0)
- PromisesObjC (2.4.1)
- TensorFlowLiteC (2.17.0)

### Pasos para la integración en el proyecto ###


import UIKit
import Firebase
import ReconoSerSDK


func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        FirebaseApp.configure()
```diff
+ Nueva - SDK 3.3.12
```
        ReconoSerSDK.shared.configure(guidAgreement: "Tu Guid Convenio aquí")
        ReconoSerSDK.shared.configureEnv(environment: .dev)

```diff
- Anterior - SDK <3.1.4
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