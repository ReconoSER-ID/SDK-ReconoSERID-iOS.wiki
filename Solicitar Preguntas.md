# Solicitar preguntas demográficas #

![preguntas.jpg](https://bitbucket.org/repo/xXM7XbG/images/3787501746-preguntas.jpg)

Método para solicitar las preguntas socio demográficas correspondientesa un ciudadano para su posterior validación.

```
#!swift

func solicitarPreguntasDemograficas(guidCiu:String, completionHandler: @escaping (SolicitarPreguntaDemografica?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidCiu            | String        | SI            | Es el identificador único del ciudadano
 completionHandler  | Callback      | SI            | Retorna un objeto "SolicitarPreguntaDemografica" o un objeto "ErrorEntransaccion"

# SolicitarPreguntaDemografica #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 idCuestionario       | String                |  Es el identificador del cuestionario
 registroCuestionario | Int                   |  Es el número de registro del cuestionario
 Preguntas            | [Pregunta]            |  Lista de preguntas y opciones de respuesta con sus identificadores
 respuestaTransaccion | String                |  Respuesta de la transacción

# Pregunta #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 idPregunta           | String                |  Es el identificador de la pregunta
 textoPregunta        | Int                   |  Texto de la pregunta
 opcionesRespuestas   | [OpcionRespuesta]     |  Arreglo con las opciones de respuesta

# OpcionRespuesta #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 idRespuesta          | String                |  Es el identificador de la respuesta
 textoRespuesta       | String                |  Texto de la respuesta

# RespuestaTransaccion #

Modelo que almacena el código y descripción de un error

Parámetro             | Tipo               |  Requerido    |  Descripción
--------------------- | ------------------ | ------------- | -------------
 esExitosa            | Bool               | SI            | Estado de respuesta
 errorEntransaccion   | ErrorEntransaccion | SI            | Error de transacción

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 codigo             | String        | SI            | Código del error
 descripcion        | String        | SI            | Descripción del error

### Ejemplo de implementación ###

```
#!swift
let guidCiu: String = "YourGuidCiu"

ServiciosOlimpia.sharedInstance.solicitarPreguntasDemograficas(guidCiu: guidCiu, completionHandler:{(solicitarPreguntaDemografica, error) in
             
//Implementación ...

})
```

### Ejemplo de implementación UI ###

```
#!swift
let guidCitizen: String = "YourGuidCitizen"

let formQuestions:FormQuestions = FormQuestions()

formQuestions.getFormQuestionViewController(guidCitizen: guidCitizen, delegate: self, completionHandler: { (formQuestionViewController, error) in
            self.hideLoader()
            
            if (error != nil) {
                //Implementación ...
                return
            }
            
            let navController = UINavigationController(rootViewController: formQuestionViewController!)
            self.present(navController, animated:true, completion: nil)
            
        })
```

[Home](Home)