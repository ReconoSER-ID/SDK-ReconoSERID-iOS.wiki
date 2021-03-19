# Validate OTP

Method to validate the server's OTP with the one sent by the citizen.

```
#!swift

func validateOTP(guidOTP:String, dataOTP:String, completionHandler: @escaping (ValidateOTP?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 guidOTP | String | SI | Is the unique identifier of the OTP
 dataOTP | String | SI | String containing a verification code
 completionHandler | Callback | IF | Returns a "ValidateOTP" object or an "ErrorTransaction" object

# ValidateOTP

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 isValidation | Bool | This is the response of the validation that was performed with the OTP
 transactionResponse | TransactionResponse | TransactionResponse | Transaction Response  

# TransactionResponse | TransactionResponse | TransactionResponse | TransactionResponse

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
let guidCitizen = "YourGuidCitizen"
letOTPdata = "YourOTPData".

ServicesOlimpia.sharedInstance.sendOTP(guidCiu: guidCitizen, dataOTP: dataOTP, completionHandler: {(sendOTP, error) in
                        
//Implementation ...

})
```

[Home](Home---English-Version)