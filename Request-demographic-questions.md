# Request demographic questions

![questions.jpg](https://bitbucket.org/repo/xXM7XbG/images/3787501746-preguntas.jpg)

Method to request the socio-demographic questions corresponding to a citizen for further validation.

```
#!swift

func requestDemographicQuestions(guidCiu:String, completionHandler: @escaping (RequestDemographicQuestion?, ErrorTransaction?) -> ())

```

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 guidCiu | String | SI | Is the citizen's unique identifier
 completionHandler | Callback | YES | Returns a "RequestDemographicQuestion" object or a "TransactionError" object.

# RequestDemographicQuestion | RequestDemographicQuestion | RequestDemographicQuestion

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 idQuestionnaire | String | Is the questionnaire's identifier
 QuestionnaireRegistration | Int | Is the questionnaire registration number
 Questions | [Question] | List of questions and answer options with their identifiers
 answerTransaction | String | Answer of the transaction

# Question

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 idQuestion id | String | Question identifier
 questionQuestionText | Int | Question text
 optionsAnswers | [AnswerOption] | Array with answer options

# AnswerOption | [AnswerOption] | Array with the answer options

Parameter | Type | Description
--------------------- | --------------------- | ------------- 
 idResponse | String | Response ID | Response identifier
 textResponse | String | Text of the response

# ResponseTransactionResponse

Model that stores the code and description of an error.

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
let guidCiu: String = "YourGuidCiu".

ServicesOlimpia.sharedInstance.requestDemographicQuestions(guidCiu: guidCiu, completionHandler:{(requestDemographicQuestion, error) in.
             
//Implementation ...

})
```

### Example of UI implementation ###

```
#!swift
let guidCitizen: String = "YourGuidCitizen"

let formQuestions:FormQuestions = FormQuestions()

formQuestions.getFormQuestionViewController(guidCitizen: guidCitizen, delegate: self, completionHandler: { (formQuestionViewController, error) in
            self.hideLoader()
            
            if (error != nil) {
                //Implementation ...
                return
            }
            
            let navController = UINavigationController(rootViewController: formQuestionViewController!).
            self.present(navController, animated:true, completion: nil)
            
        })
```

[Home](Home---English-Version)