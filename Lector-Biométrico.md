# **Lector Biométrico** #

## **Parámetros** ##

Parámetro           | Tipo                       |  Requerido    |  Descripción
------------------- | -------------------------- | ------------- | -------------
 guidAgreement      | String                     | SI            | Identificador único de convenio
 dataConv           | String                     | SI            | Datos adicionales
 guidCitizen        | String                     | SI            | Identificador único de ciudadano
 delegate           | BiometricReaderDelegate    | SI            | BiometricReaderDelegate
 imageToCompare     | UIImage                    | NO            | Imagen para comparar con el rostro actual
 mode               | BiometricReaderMode        | NO            | Modo de lectura (Validar Biometría/ Guardar Biometría)
 completionHandler  | Callback                   | SI            | Retorna un BiometricReaderViewController y ErrorEntransaccion

### **BiometricReaderViewController** ###

Controlador que permite reconocer un rostro y tomar una foto del mismo.

### ** BiometricReaderMode ** ###

Modo de Biometría

Modo           | Descripción         
-------------- | ------------- 
 validate      | Validar Biometría
 save          | Guardar Biometría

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

let biometricReader:BiometricReader = BiometricReader()
let biometricsConfiguration = BiometricsConfiguration(numExpresion: 3, //numero de retos
                                                              numAttempts: 1, //cantidad de intentos por reto
                                                              time: 10, tiempo por cada reto
                                                              movements: ["FACE_BLINK", "FACE_MOVE_LEFT", "FACE_SMILING"])

biometricReader.getBiometricReaderViewController(citizenData: dataCitizen, delegate: self, mode: BiometricReaderMode.validate, configuration: biometricsConfiguration, completionHandler: {(biometricReaderViewController, error) in
            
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

Protocolo que retorna la foto del rostro en un objeto UIImage y un Data.

Si se envía una imagen a comparar, retorna el objeto "CompararRostro" con el porcentaje (%) de similitud entre el rostro actual y esa imagen.

```
#!swift

func onScanFace(_ image:UIImage?, imageData:Data?, mode:BiometricReaderMode?, result:CompararRostro?,
                    validateBiometrics:ValidarBiometria?, error:ErrorEntransaccion?)
func onCloseBiometricReader(view:UIViewController)
```
### ** ValidarBiometria ** ###

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 esValido             | Bool                  |  Es la aceptación o no de la validación
 score                | String                |  Es el puntaje máximo según la validación
 intentos             | Int                   |  Cantidad de intentos del ciudadano
 respuestaTransaccion | RespuestaTransaccion  |  Respuesta de la transacción  

## **CompararRostro** ##

Modelo que almacena el porcentaje (%) de similitud entre el rostro actual y la imagen a comparar suministrada.

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 Similitud          | Double        | SI            | Porcentaje (%) de similitud entre el rostro actual y la imagen a comparar suministrada.

### **Ejemplo de implementación** ###

```
#!swift

extension YourViewController:BiometricReaderDelegate {

    func onCloseBiometricReader(view: UIViewController) {
        //Implementación ...
    }

    func onScanFace(_ image: UIImage?, imageData: Data?, mode: BiometricReaderMode?, result: CompararRostro?, validateBiometrics: ValidarBiometria?, error: ErrorEntransaccion?) {
        //Implementación ...
    }
}
```

![Ejemplo.jpg](https://bitbucket.org/repo/xXM7XbG/images/225936186-Ejemplo.jpg)


[Atrás](Home) | [Lector para Cédula de ciudadania](Lector%20Documento)