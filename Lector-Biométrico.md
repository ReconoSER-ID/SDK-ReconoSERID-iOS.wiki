```diff
+ Nueva Lector Biométrico - SDK 3.1.4
```      
Este apartado describe cómo se realiza el llamado de la validación de Biométrica del SDK.

# **Lector Biométrico** #

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso al método de `BiometricConfiguration` el cual cuenta con el método encadenado `startProcess` y este recibe una referencia del `UIViewController` principal.
```swift
BiometricConfiguration().startProcess(from: self) { (primera_foto, segunda_foto, error) in
 //implementacion
}
```
**Metodos encadenados de configuracion:**

Metodo           | Tipo                       |  Requerido    |  Descripción
------------------- | -------------------------- | ------------- | -------------
theme | [SDKTheme](/SDK-iOS/Marca-Blanca) | NO | Configuración de colores y logo del módulo de Biometría.
mode | AVCaptureDevice.Position | NO | Modo de lectura (back/front)
processTime  | Int| NO | Tiempo de duración de la validación facial.
attempts | Int | NO | Numero de intentos para poder realizar una validación exitosa
enableView | String, isEnabled: Bool | NO | habilita el uso de las vistas auxiliares como tutorial, previsualización, resultado   
tutorialConfiguration | TutorialConfiguration | NO | Configuración de los textos de la vista de tutorial.
enableAccessibility | Bool |  NO | habilita la opción de Text To Speech sobre los textos de las vistas de Biometría.

>para el uso de enableView se utilizan las siguientes constantes para habilitar las vistas auxiliares de Tutorial, previsualización y resultado.
>* BiometricConfiguration.tutorial
>* BiometricConfiguration.preview
>* BiometricConfiguration.result

## **Respuesta Biometría:**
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
R_118 | No se han otorgado los permisos de la cámara
R_119 | La cámara no se encuentra disponible
R_120 | Se ha presentado un error en la cámara
R_121 | La operación ha sido cancelada por el usuario

### **Ejemplo de implementación** ###

```swift
BiometricConfiguration()
                    .theme(biometricTheme)
                    .mode(.front)
                    .processTime(processTime)
                    .attempts(attempts)
                    .tutorialConfiguration(tutConfig)
                    .enableView(BiometricConfiguration.tutorial, isEnabled: true)
                    .enableView(BiometricConfiguration.preview, isEnabled: true)
                    .enableView(BiometricConfiguration.result, isEnabled: true)
                    .enableAccessibility(true)
                    .startProcess(from: self) { (biometric, biometricGesture, error) in
// Su implementacion
}

```

[Atrás](Home) | [Lector para Cédula de ciudadania](Lector%20Documento)

```diff
- Anterior - Lector Biométrico - SDK <3.0.3
```
# **Lector Biométrico** #

## **Parámetros** ##

Parámetro           | Tipo                       |  Requerido    |  Descripción
------------------- | -------------------------- | ------------- | -------------
 delegate           | BiometricReaderDelegate    | SI            | BiometricReaderDelegate
 mode               | AVCaptureDevice.Position | SI      | Modo de lectura (back/front) 
 completionHandler  | Callback                   | SI            | Retorna un BiometricReaderViewController y TransactionError 

### **BiometricReaderViewController** ###

Controlador que permite reconocer un rostro y tomar una foto del mismo.

### **ErrorEntransaccion** ###

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 code           | String        | SI            | Código del error
 message | String        | SI            | Descripción del error

## **Tipos de error** ##

Código           | Descripción         
---------------- | ------------- 
 R_109  | El SDK no se encuentra configurado.           
 R_101  | El convenio no se encuentra activo            
 R_100  | No se pudo conectar con el servidor           
 R_102  | El servicio no se encuentra habilitado        
 R_104  | No se pudo cargar la imagen                   
 R_105  | No se pudo guardar la imagen                  
 R_106  | No se pudo procesar la imagen                 
 R_108  | Se ha excedido el tiempo de espera            
 R_118  | No se han otorgado los permisos de la cámara  
 R_119  | La cámara no se encuentra disponible          
 R_120  | Se ha presentado un error en la cámara        
 R_121  | La operación ha sido cancelada por el usuario 
 R_103  | Se ha presentado un error desconocido         

### **Ejemplo de implementación** ###

```swift
#!swift

let biometricReader:BiometricReader = BiometricReader()

biometricReader.getBiometricReaderViewController(delegate: self, mode: .front, completionHandler: {(biometricReaderViewController, error) in
            
            if (error != nil) {
                //Implementación en caso de error
                return
            }
            
            self.biometricReaderViewController = biometricReaderViewController
            biometricReaderViewController?.modalPresentationStyle = .overFullScreen //For iOS 13
            self.present(biometricReaderViewController!, animated:false, completion: nil)
        })
```

### **BiometricReaderDelegate** ###

Protocolo que retorna dos fotos del rostro en un objetos  tipo UIImage

```swift
#!swift

func onScanFace(biometric: UIImage?, biometricGesture: UIImage?)
func onBiometricError(error: TransactionError)
```
### **Ejemplo de implementación** ###

```swift
#!swift

extension YourViewController:BiometricReaderDelegate {
  func onScanFace(biometric: UIImage?, biometricGesture: UIImage?) {
    //Implementación ..
  }
    
  func onBiometricError(error: TransactionError) {
    //Implementación ..
  }
}
```

![Ejemplo.jpg](https://bitbucket.org/repo/xXM7XbG/images/225936186-Ejemplo.jpg)


[Atrás](Home) | [Lector para Cédula de ciudadania](Lector%20Documento)