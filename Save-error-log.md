# Save error log

Method to save application error log.

```
#!swift

func savelogError(error:SaveLogErrorIn, completionHandler: @escaping (SaveLogError?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------------ | ------------- | -------------
 SaveLogErrorIn | SaveLogErrorIn | IF | SaveLogErrorIn Object
 completionHandler | Callback | YES | Returns a "SaveLogError" object or an "ErrorEntransaction" object

| SaveLogErrorIn

Parameter | Type | Required | Description
------------------- | ------------------ | ------------- | -------------
 guidConv | String | SI | Unique identifier of the convention
 text | String | SI | Descriptive text of the error message
 component | String | SI | Name of the error's component
 user | String | SI | User who uses the application

SaveLogError # SaveLogError # Parameter | Type | Required

Parameter | Type | Required | Description
--------------------- | ------------------ | ------------- | -------------
 isSuccessful | Bool | YES | Response status
 errorTransactionError | TransactionError | YES | TransactionError | YES | Transaction Error

# TransactionResponse

Model that stores the code and description of an error.

Parameter | Type | Required | Description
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
let error: SaveLogErrorIn = YourSaveLogErrorIn

ServicesOlimpia.sharedInstance.saveLogError(error: error, completionHandler: {(saveLogError, error) in
            
//Implementation ...

})
```

[Home](Home---English-Version)