# Citizen Query

Method to validate the status of a citizen, to determine in which stage he/she is, and which services he/she has completed.

```
#!swift

func queryCitizen(guidCiu:String, completionHandler: @escaping (QueryCitizen?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 guidCiu | String | SI | Is the citizen's unique identifier
 completionHandler | Callback | IF | Returns a "QueryCitizen" object or an "ErrorTransaction" object

| QueryCitizen

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 citizen | Citizen | This is the object that describes the citizen and the fields he/she has already filled in.
 status | [Status] | A list of the status object with the services approved in the system.
 transactionResponse | String | Transaction response

# Citizen

Parameter | Type | Required | Description
-------------------- | ------------------ | ------------- | -------------
 guidCiu | String | SI | Citizen's identifier
 guidConv | String | SI | Unique identification of agreement
 typeDoc | String | SI | Document type
 numDoc | String | SI | Document number
 email | String | SI | Customer email address
 codCountry | String | SI | Country code
 cellphone | String | SI | Mobile phone number
 dataAdi | String | SI | Additional data

# Status

Parameter | Type | Required | Description
-------------------- | ------------------ | ------------- | -------------
 service | String | SI | Is the name of the service
 Completed | Bool | YES | Is validation to know if the citizen used it.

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
let guidCiu: String = "YourGuidCiu".

ServicesOlympia.sharedInstance.queryCitizen(guidCiu: guidCiu, completionHandler: {(queryCitizen, error) in.
             
//Implementation ...

})
```

[Home](Home---English-Version)