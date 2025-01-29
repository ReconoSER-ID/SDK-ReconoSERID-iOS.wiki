# Validate Biometrics

Method that validates the authenticity of a biometric against the one stored in the database.

```
#!swift

func validateBiometrics(validateBiometrics:ValidateBiometricsIn, completionHandler: @escaping (ValidateBiometrics?, ErrorTransaction?) -> ())

```

### **Next New Validate Biometrics** ###

```
#!swift

```

## Parameters ## Parameter

Parameter | Type | Required | Description
--------------------- | -------------------- | ------------- | -------------
 ValidarBiometriaIn | ValidarBiometriaIn | SI | ValidarBiometriaIn Object
 completionHandler | Callback | IF | Returns a "ValidarBiometria" object or an "ErrorEntransaction" object

# ValidarBiometriaIn | ValidarBiometriaIn

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 guidCiu | String | Citizen's unique identification
 idService | String | String | Id of the service
 biometria | String | Biometrics | Biometric data
 format | String | Type of image format

# Subtype
![Screenshot 2019-08-08 at 2.14.48 p. m..png](https://bitbucket.org/repo/xXM7XbG/images/2543850953-Captura%20de%20Pantalla%202019-08-08%20a%20la%28s%29%202.14.48%20p.%20m..png)
# ValidateBiometry #

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 isValid | Bool | It is the acceptance or not of the validation.
 score | String | The maximum score according to the validation.
 attempts | Int | Number of attempts of the citizen
 responseTransaction | TransactionResponse | Transaction Response | Response of the transaction  

# Transaction Response | Transaction Response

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
let biometricData: ValidateBiometricsIn = YourValidateBiometricsIn

ServicesOlimpia.sharedInstance.validateBiometrics(validateBiometrics: biometricData, completionHandler:{(validateBiometrics, error) in
            
//Implementation ...

})
```

[Home](Home---English-Version)