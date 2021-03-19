# Save Citizen

Method to save a citizen's registration information.

```
#!swift

func saveCitizen(citizen:CitizenIn, completionHandler: @escaping (SaveCitizen?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 citizen | CitizenIn | IF | CitizenIn Object
 completionHandler | Callback | IF | Returns a "SaveCitizen" object or an "ErrorTransaction" object.

# CitizenIn

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 guidConv | String | String | Unique agreement identification
 guidCiu | String | Identifier of the citizen
 typeDoc | String | Document type
 numDoc | String | Document number
 email | String | Customer's email address
 cellphone | String | Mobile phone number
 dataAdi | String | Additional data
 processConvGuid | String | String | Identifier of the agreement process
 advisor | String | Advisor Login
 headquarters | String | String | Headquarters code

# String | SaveCitizen | Parameter | Type | Description

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 guidCiu | String | String | Citizen's unique identifier
 firstName | String | Citizen's first name
 secondFirstName | String | Citizen's second name
 firstName | String | String | Citizen's first last name
 secondSurname | String | Citizen's second surname
 alive | Bool | Indicates if the citizen is alive
 statusDoc | String | Document status
 dateExp | String | Date of issuance of the document
 dateNac | String | Date of birth of the citizen
 location | String | String | User who stored the information
 responseTransaction | String | Response of the transaction

# Transaction Response

Template that stores the code and description of an error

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
let citizen:CitizenIn = YourCitizenIn

ServicesOlympia.sharedInstance.saveCitizen(citizen: citizen, completionHandler: {(saveCitizen, error) in
                       
//Implementation ...

})
```

[Home](Home---English-Version)