# Save Document

Method to save a document (BarCode)

```
#!swift

func saveDocument(documentType: String, barcode: String, completionHandler: @escaping (SaveDocument?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 typeDocument | String | SI | Type of document to save
 barcode | String | YES | Text string with the barcode information of the document to be saved
 completionHandler | Callback | YES | Returns a "SaveDocument" object or an "ErrorTransaction" object

# SaveDocument | SaveDocument

Parameter | Type | Description
-------------------------- | --------------------- | ------------- 
 numDoc | String | Unique document number
 firstSurname | String | This is the person's first surname
 secondLastName | String | Is the person's second last name
 firstFirstName | String | is the person's first name
 middleFirstName | String | is the person's middle name
 sex | String | Sex of the person
 dateBirthDate | String | Date of birth of the person
 rh | String | RH of the person
 transactionReply | TransactionReply | TransactionReply | Transaction response

# TransactionReply | TransactionResponse | TransactionResponse

Template storing the code and description of an error

Parameter | Type | Type | Required | Description
--------------------- | ------------------ | ------------- | -------------
 isSuccessful | Bool | YES | Response status
 errorTransactionError | TransactionError | YES | Transaction Error

## TransactionError ## TransactionError ##

Model that stores the code and description of an error.

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 code | String | IF | Error code
 description | String | SI | Error Description

### Implementation example ###

```
#!swift
let barcode = "YourBarcode".

 ServicesOlimpia.sharedInstance.saveDocument(typeDocument: "CC", barcode: barcode, completionHandler: {(saveDocument, error) in.
            
//Implementation ...

})
```

[Home](Home---English-Version)