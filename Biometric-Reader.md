## **Biometric Reader** ## **Parameters** ##

## **Parameters** ##

Parameter | Type | Required | Description
------------------- | -------------------------- | ------------- | -------------
 guidAgreement | String | SI | Unique agreement identifier
 dataConv | String | SI | Additional data
 guidCitizen | String | SI | Citizen's unique identifier
 delegate | BiometricReaderDelegate | SI | BiometricReaderDelegate
 imageToCompare | UIImage | NO | Image to compare with the current face
 mode | BiometricReaderMode | NO | Read Mode (Validate Biometrics/Save Biometrics)
 completionHandler | Callback | YES | Returns a BiometricReaderViewController and ErrorEntransaction

### **BiometricReaderViewController** ###

Controller that allows to recognize a face and take a picture of it.

BiometricReaderMode** ### **BiometricReaderMode** ###

Biometric Mode

Mode | Description         
-------------- | ------------- 
 validate | Validate Biometrics
 save | Save Biometrics

### **ErrorTransaction** ###

Model that stores the code and description of an error.

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 code | String | SI | Error code
 description | String | SI | Description of the error

## **Error types** ##

Code | Description         
---------------- | ------------- 
 R_101 | Agreement is not active
 R_102 | The agreement does not have this service enabled        
 R_103 | Server error 
 R_105 | Error saving image 
 R_106 | Could not process the image

### **Implementation Example** ###

```
#!swift

let biometricReader:BiometricReader = BiometricReader()
let biometricsConfiguration = BiometricsConfiguration(numExpresion: 3, //numero de retos
                                                              numAttempts: 1, //cantidad de intentos por reto
                                                              time: 10, tiempo por cada reto
                                                              movements: ["FACE_BLINK", "FACE_MOVE_LEFT", "FACE_SMILING"])

biometricReader.getBiometricReaderViewController(citizenData: dataCitizen, delegate: self, mode: BiometricReaderMode.validate, configuration: biometricsConfiguration, completionHandler: {(biometricReaderViewController, error) in
            
            if (error != nil) {
                //Implementation in case of error
                return
            }
            
            biometricReaderViewController?.modalPresentationStyle = .overFullScreen //For iOS 13
            self.present(biometricReaderViewController!, animated:false, completion: nil)
        })
```

**BiometricReaderDelegate** ### **BiometricReaderDelegate** ###.

Protocol that returns the picture of the face in a UIImage object and a Data.

If an image is sent to compare, it returns the ``CompareFace`` object with the percentage (%) of similarity between the current face and that image.

```
#!swift

func onScanFace(_ image:UIImage?, imageData:Data?, mode:BiometricReaderMode?, result:CompareFace?,
                    validateBiometrics:ValidateBiometrics?, error:ErrorEntransaction?)
func onCloseBiometricReader(view:UIViewController)
```
### ** ValidateBiometricReader ** #####

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 isValid | Bool | Is the acceptance or not of the validation.
 score | String | The maximum score according to the validation.
 attempts | Int | Number of attempts of the citizen
 transactionResponse | Transaction Response | Transaction response  

## **CompareRostro** ##

Model that stores the percentage (%) of similarity between the current face and the supplied image to compare.

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 Similarity | Double | SI | Percentage (%) of similarity between the current face and the supplied image to compare.

### **Implementation Example** ###

```
#!swift

extension YourViewController:BiometricReaderDelegate {

    func onCloseBiometricReader(view: UIViewController) {
        //Implementation ...
    }

    { func onScanFace(_ image: UIImage?, imageData: Data?, mode: BiometricReaderMode?, result: CompareFace?, validateBiometrics: ValidateBiometrics?, error: ErrorEntransaction?) { //Implementation... }
        //Implementation ...
    }
}
```

![Example.jpg](https://bitbucket.org/repo/xXM7XbG/images/225936186-Ejemplo.jpg)


[Back](Home---English-Version) | [Citizen Colombian card reader](Citizenship-Colombian-Card)