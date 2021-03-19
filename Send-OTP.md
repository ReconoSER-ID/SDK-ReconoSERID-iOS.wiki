# Send OTP

Method that requests the server to send an OTP, for the validation of an email or mobile number.

```
#!swift

func sendOTP(guidCiu:String, dataOTP:DataOTP, completionHandler: @escaping (SendOTP?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 OTP data | OTP Data | SI | OTP Data Object
 completionHandler | Callback | IF | Returns a "SendOTP" object or an "ErrorTransaction" object

# OTP Data | OTP Data

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 OTP type | String | OTP type
 message | String | Message

# SendOTP # Parameter | Type | Description

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 guidOTP | String | Unique identifier of the OTP
 TransactionReply | Transaction Response | Transaction Response | Transaction Response  

# TransactionResponse | TransactionResponse | TransactionResponse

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