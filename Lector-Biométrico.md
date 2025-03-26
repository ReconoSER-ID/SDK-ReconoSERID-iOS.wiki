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