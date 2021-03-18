## **Barcode reader** ##

## **Parameters** ##

Parameter | Type | Required | Description
------------------- | ----------------------- | ------------- | -------------
 guidAgreement | String | SI | Unique convention identifier
 dataConv | String | SI | Additional data
 delegate | BarcodeReaderDelegate | SI | BarcodeReaderDelegate | SI | BarcodeReaderDelegate
 completionHandler | Callback | YES | Returns a BarcodeReaderViewController and ErrorEntransaction

BarcodeReaderViewController** ### **BarcodeReaderViewController** ###

Controller that allows scanning the barcode of the document

### **ErrorTransactionErrorEntransaction** ###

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
 R_103 | Server Error 

R_103 | Server Error ### **Implementation Example** ###

```
#!swift

let guidAgreement:String = "Your unique convention identifier".
let dataConv:String = "Additional data"

let barcodeReader:BarcodeReader = BarcodeReader()
        barcodeReader.getBarcodeReaderViewController(guidAgreement: guidAgreement, dataConv: dataConv, delegate: self, completionHandler: {(barcodeReaderViewController, error) in
            self.hideLoader()
            
            if (error != nil) {
                //Implementation for error case
                return
            }
            
            barcodeReaderViewController?.modalPresentationStyle = .overFullScreen //For iOS 13
            self.present(barcodeReaderViewController!, animated:false, completion: nil)
        })
```

### **BarcodeReaderDelegate** ###

Protocol that returns a String with the result of the PDF417 barcode of the document.

```
#!swift

func onScanBarcode(result: String)
func onCloseDocumentReader(view: UIViewController)
```

### **Implementation example** #####

```
#!swift

extension YourViewController: BarcodeReaderDelegate {
    func onCloseDocumentReader(view: UIViewController) {
        //Implementation ...
    }

    func onScanBarcode(result: String) {
        //Implementation ...
    }
}
```

![barcode.jpg](https://bitbucket.org/repo/xXM7XbG/images/4221311490-barcode.jpg)

[Home](Home---English-Version)