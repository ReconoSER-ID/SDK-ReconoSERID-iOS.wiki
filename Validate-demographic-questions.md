# Validate demographic questions

Method to validate that the answers sent by the citizen are those expected to process a score (SCORE) and determine if the validation is OK.

```
#!swift

func validarRespuestaDemograficas(guidCiu: String, idCuestionario:String, registroCuestionario:Int, respuestas:[RespuestasIn], completionHandler: @escaping (ValidarRespuestaDemografica?, ErrorEntransaccion?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
----------------------- | --------------- | ------------- | -------------
 guidCiu | String | SI | Is the citizen's unique identifier
 idQuestionnaire | String | SI | Is the identifier of the questionnaire
 registrationQuestionnaire | Int | SI | Is the registration number of the questionnaire.
 answers.            responsesIn] | IF | SI | Array of the ResponsesIn object.
 completionHandler | Callback | IF | IF | Returns a "ValidateDemographicResponse" object or an "ErrorTransaction" object.

| ResponsesIn

Parameter | Type | Required | Description
----------------- | -------------- | ------------- | -------------
 idQuestionId | String | IF | Is the identifier of the question
 idAnswer | String | String | YES | Is the identifier of the answer

# ValidateDemographicResponse | String | Yes | Yes

Parameter | Type | Required | Description
----------------------- | ---------------------- | ------------- | -------------
 score | String | IF | Is the maximum score according to the validation
 isValid | Bool | YES | Is the acceptance or not of the validation.
 transactionResponse | TransactionResponse | YES | Transaction response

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
let guidCiu: String = "TuGuidCiu".
let idQuestionnaire: String = "YourQuestionnaireId".
let registerQuestionnaire: Int = "YourRegisterQuestionnaire"
let answers: [AnswersIn] = YourAnswers

ServicesOlimpia.sharedInstance.validateDemographicResponse(guidCiu: guidCiu, idQuestionnaire: idQuestionnaire, recordQuestionnaire: recordQuestionnaire, answers: answers, completionHandler: {(validateDemographicResponse, error) in
             
//Implementation ...

})
```

[Home](Home---English-Version)