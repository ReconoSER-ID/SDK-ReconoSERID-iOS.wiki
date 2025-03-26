## **Biometric Reader** ##

## **Parameters** ##

Parameter | Type | Required | Description
------------------- | -------------------------- | ------------- | -------------
 delegate | BiometricReaderDelegate | YES | BiometricReaderDelegate
 mode | AVCaptureDevice.Position | YES | Read Mode (back/front) 
 completionHandler | Callback | YES | Returns a BiometricReaderViewController and TransactionError 

### **BiometricReaderViewController** ###

Controller that allows to recognize a face and take a picture of it.

### **TransactionError** ###

Model that stores the code and description of an error.

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 code | String | SI | Error code
 message | String | SI | Description of the error

## **Error types** ##

Code | Description         
---------------- | ------------- 
 R_109 | The SDK is not configured. 
 R_101 | The agreement is not active. 
 R_100 | Could not connect to the server. 
 R_102 | The service is not enabled. 
 R_104 | Could not load the image. 
 R_105 | Could not save the image. 
 R_106 | Could not process the image. 
 R_108 | The waiting time has been exceeded. 
 R_118 | Camera permissions have not been granted. 
 R_119 | The camera is not available. 
 R_120 | An error has occurred in the camera. 
 R_121 | The operation has been canceled by the user. 
 R_103 | An unknown error has occurred. 

### **Implementation Example** ###

```swift
#!swift

let biometricReader:BiometricReader = BiometricReader()

biometricReader.getBiometricReaderViewController(delegate: self, mode: .front, completionHandler: {(biometricReaderViewController, error) in
            
            if (error != nil) {
                //Implementation in case of error
                return
            }
            
            biometricReaderViewController?.modalPresentationStyle = .overFullScreen //For iOS 13
            self.present(biometricReaderViewController!, animated:false, completion: nil)
        })
```

**BiometricReaderDelegate**

Protocol that returns two pictures of the face in a UIImage object.

If an image is sent to compare, it returns the ``CompareFace`` object with the percentage (%) of similarity between the current face and that image.

```swift
#!swift

func onScanFace(biometric: UIImage?, biometricGesture: UIImage?)
func onBiometricError(error: TransactionError)
```
### **Implementation Example** ###

```swift
#!swift

extension YourViewController:BiometricReaderDelegate {
  func onScanFace(biometric: UIImage?, biometricGesture: UIImage?) {
    //Implementation ..
  }
    
  func onBiometricError(error: TransactionError) {
    //Implementation ..
  }
}
```

![Example.jpg](https://bitbucket.org/repo/xXM7XbG/images/225936186-Ejemplo.jpg)


[Back](Home---English-Version) | [Citizen Colombian card reader](Citizenship-Colombian-Card)