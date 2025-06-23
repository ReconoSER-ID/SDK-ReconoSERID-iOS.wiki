```diff
+ Nuevo Lector codigo de barras - SDK 3.1.0
```   
Este apartado describe cómo se realiza el llamado del lector de codigo de barras del SDK.

# **Lector Biométrico** #

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso al método de `BarcodeConfiguration` el cual cuenta con el método encadenado `startProcess` y este recibe una referencia del `UIViewController` principal.
```swift
BarcodeConfiguration().startProcess(from: self) { (primera_foto, segunda_foto, error) in
 //implementacion
}
```

**Metodos encadenados de configuracion:**

Metodo           | Tipo                       |  Requerido    |  Descripción
------------------- | -------------------------- | ------------- | -------------
theme | [SDKTheme](/SDK-iOS/Marca-Blanca) | NO | Configuración de colores y logo del módulo de Biometría.
initialTime | Int | NO | timepo de espera antes de iniciar el escaneo. 
processTime  | Int| NO | Tiempo de duración de la validación facial.
closeOption | Bool | NO | Habilita el boton para cerrar la vista

## **Respuesta Barcode:**
**Tipos en el  callback de respuesta:**

parametro | Tipo |
-------|----------
data | Document?
error | TransactionError?

### **Document** ###
```swift
    public let nuip: String
    public let type: DocumentType
    public let firstName: String
    public let secondName: String
    public let firstLastName: String
    public let secondLastName: String
    public let gender: String
    public let height: String
    public let rh: String
    public let birthDate: String
    public let expeditionDate: String
    public let birthPlace: String
    public let expeditionPlace: String
```


### **TransactionError** ###

Modelo que almacena el código y descripción de un error
```swift
    public var message: String
    public var code: String
    public var type: TransactionErrorType
```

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
BarcodeConfiguration()
                    .theme(theme)
                    .initialTime(5)
                    .processTime(60)
                    .closeOption(true)
                    .startProcess(from: self) { (result, error) in
   // imnplementacion
}
```



[Home](Home)

```diff
- Anterior Lector codigo de barras - SDK 3.0.3
```  

# **Lector Barcode** #

## **Parámetros** ##

Parámetro           | Tipo                    |  Requerido    |  Descripción
------------------- | ----------------------- | ------------- | -------------
 guidAgreement      | String                  | SI            | Identificador único de convenio
 dataConv           | String                  | SI            | Datos adicionales
 delegate           | BarcodeReaderDelegate   | SI            | BarcodeReaderDelegate
 completionHandler  | Callback                | SI            | Retorna un BarcodeReaderViewController y ErrorEntransaccion

### **BarcodeReaderViewController** ###

Controlador que permite escanear el código de barras del documento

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

### **Ejemplo de implementación** ###

```
#!swift

let guidAgreement:String = "Tu identificador único de convenio"
let dataConv:String = "Datos adicionales"

let barcodeReader:BarcodeReader = BarcodeReader()
        barcodeReader.getBarcodeReaderViewController(guidAgreement: guidAgreement, dataConv: dataConv, delegate: self, completionHandler: {(barcodeReaderViewController, error) in
            self.hideLoader()
            
            if (error != nil) {
                //Implementación para caso de error
                return
            }
            
            barcodeReaderViewController?.modalPresentationStyle = .overFullScreen //For iOS 13
            self.present(barcodeReaderViewController!, animated:false, completion: nil)
        })
```

### **BarcodeReaderDelegate** ###

Protocolo que retorna un String con el resultado del barcode PDF417 del documento

```
#!swift

func onScanBarcode(result: String)
func onCloseDocumentReader(view: UIViewController)
```

### **Ejemplo de implementación** ###

```
#!swift

extension YourViewController: BarcodeReaderDelegate {
    func onCloseDocumentReader(view: UIViewController) {
        //Implementación ...
    }

    func onScanBarcode(result: String) {
        //Implementación ...
    }
}
```

![barcode.jpg](https://bitbucket.org/repo/xXM7XbG/images/4221311490-barcode.jpg)

[Home](Home)