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