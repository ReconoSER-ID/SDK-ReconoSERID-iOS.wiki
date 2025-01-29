# Save Biometrics

Method to save a citizen's biometric information.

```
#!swift

func saveBiometrics(biometrics:SaveBiometricsIn, completionHandler: @escaping (SaveBiometrics?, ErrorTransaction?) -> ())

```
```diff
- Next New Save Biometrics
```

```
#!swift

```

## Parameters ## Parameter

Parameter | Type | Required | Description
--------------------- | -------------------- | ------------- | -------------
 SaveBiometryIn | SaveBiometryIn | IF | SaveBiometryIn Object
 completionHandler | Callback | YES | Returns a "SaveBiometry" object or "ErrorTransaction" object

| SaveBiometryIn

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 guidCiu | String | Citizen's unique identification
 idService | String | String | Id of the service
 subtype | String | Differentiates the service
 value | String | String | Biometric data
 format | String | Type of image format
 dataAdi data | String | Additional data
 user | String | String | User saving information

# Subtype
![Screenshot 2019-08-08 at 2.14.48 p. m..png](https://bitbucket.org/repo/xXM7XbG/images/2543850953-Captura%20de%20Pantalla%202019-08-08%20a%20la%28s%29%202.14.48%20p.%20m..png)
# SaveBiometry #

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 guidBio | String | Biometrics Unique Identifier
 transactionResponse | TransactionResponse | TransactionResponse | TransactionResponse  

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
let saveBiometryData: SaveBiometryIn = YourSaveBiometryData

ServicesOlimpia.sharedInstance.saveBiometria(biometria: saveBiometriaData, completionHandler:{(saveBiometria, error) in.
            
//Implementation ...

})
```

[Home](Home---English-Version)