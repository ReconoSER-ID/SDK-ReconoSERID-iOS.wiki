# Consult Agreement

Method to query if the customer's agreement is active according to the supplied id.

```
#!swift

func queryConvention(guidConv: String, dataConv: String, completionHandler: @escaping (QueryConvention?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 guidConv | String | SI | Unique convention identifier
 dataConv | String | SI | Additional data
 completionHandler | Callback | IF | Returns a "QueryConvention" object or an "ErrorTransaction" object

# QueryAgreement | QueryAgreement

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 statusActive | Bool | Status of the convention
 servicesConv | ServicesConv | Services of the agreement
 transactionResponse | TransactionResponse | TransactionResponse | Transaction Response  

servicesConv ## servicesConv ##

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 ServiceID | Int | Service ID
 serviceName | String | Service Name | Service Name
 typeService | String | Type of service 
 subtype | String | Subtype of the service 
 CaptureLevel | Int | Capture level  
 methodCaptureMethod | Int | Identifies capture method  
 continueProcess | Bool | If continued when validating
 retries | Int | Number of times it can be reattempted  
 waitRetries | Int | Waiting time between retries 

# TransactionResponse | Int | Int | Int | Int | Int | Int | Int | Int | Int | Int | Int

Template that stores the code and description of an error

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

### Example of implementation ###

```
#!swift
let guidConvenio = "YourGuidConvenio".
let agreementData = "YourAgreementData".

ServicesOlimpia.sharedInstance.queryConvention(guidConv: guidConvention, dataConv: dataConvention, completionHandler: {(queryConvention, error) in
            self.view.hideLoader()
            
//Implementation ...

})
```

[Home](Home---English-Version)