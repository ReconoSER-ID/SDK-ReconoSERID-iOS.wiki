## **Citizenship Card Reader** ## **Parameters** ## **Parameters** ##

## **Parameters** ##

Parameter | Type | Required | Description
------------------- | ----------------------- | ------------- | -------------
 guidAgreement | String | SI | Unique convention identifier
 dataConv | String | SI | Additional data
 guidCitizen | String | SI | Unique citizen identifier
 delegate | DocumentReaderDelegate | SI | DocumentReaderDelegate
 mode | DocumentReaderMode | IF | DocumentReaderMode
 completionHandler | Callback | YES | YES | Returns a DocumentReaderViewController and ErrorTransaction

DocumentReaderViewController** ### **DocumentReaderViewController** ###

Controller that allows to extract the OCR of the ID document

**DocumentReaderMode** ### **DocumentReaderMode** ###

Document scanning mode

Case | Description         
------------------ | ------------- 
 front | front       
 back | Reverse        

### **ErrorTransactionError** ###

Model that stores the code and description of an error.

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 code | String | IF | Error code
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

let documentReader:DocumentReader = DocumentReader()
 documentReader.getDocumentReaderViewController(guidAgreement: YourGuidAgreement, dataConv: YourDataConv, guidCitizen: YourGuidCitizen, delegate: YourDelegate, mode: YourMode, completionHandler: {(documentReaderViewController, error) in
            
            if (error != nil) {
                //Implementation in case of error
                return
            }
            
            documentReaderViewController?.modalPresentationStyle = .overFullScreen //For iOS 13
            self.present(documentReaderViewController!, animated:false, completion: nil)
        })
```

**DocumentReaderDelegate** ### **DocumentReaderDelegate** ###

Protocol that returns the document picture according to the provided "DocumentReaderMode", in a UIImage and a Data object.

In the result parameter returns the OCR of the document according to the provided DocumentReaderMode.

```
#!swift

func onScanDocument(_ image: UIImage?, imageData: Data?, mode: DocumentReaderMode, result: String?, error: ErrorEntransaction?)
func onCloseDocumentReader(view: UIViewController)

```

**Implementation example** ### **Implementation example** ###

```
#!swift

extension YourViewController: DocumentReaderDelegate {
    func onCloseDocumentReader(view: UIViewController) {
        //Implementation ...
    }

    func onScanDocument(_ image: UIImage?, imageData: Data?, mode: DocumentReaderMode, result: String?, error: ErrorEnTransaction?) { {
        //Implementation ...
    }
}
```

![document.jpg](https://bitbucket.org/repo/xXM7XbG/images/836902937-documento.jpg)

[Back](Lector%20Biometric) | [Barcode Reader for Citizenship Card](Lector%20Barcode)