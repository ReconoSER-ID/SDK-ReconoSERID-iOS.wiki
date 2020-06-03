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