# Guardar Documento #

Método para guardar un documento (BarCode)

```
#!swift

func guardarDocumento(tipoDocumento: String, barcode: String, completionHandler: @escaping (GuardarDocumento?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 tipoDocumento      | String        | SI            | Tipo de documento a guardar
 barcode            | String        | SI            | Cadena de texto con la información del barcode del   documento a guardar
 completionHandler  | Callback      | SI            | Retorna un objeto "GuardarDocumento" o un objeto "ErrorEntransaccion"

# GuardarDocumento #

Parámetro                  | Tipo                  |  Descripción
-------------------------- | --------------------- | ------------- 
 numDoc                    | String                |  Es el número único de documento
 primerApellido            | String                |  Es el primer apellido de la persona
 segundoApellido           | String                |  Es el segundo apellido de la persona
 primerNombre              | String                |  Es el primer nombre de la persona
 segundoNombre             | String                |  Es el segundo nombre de la persona
 sexo                      | String                |  Sexo de la persona
 fechaDeNacimiento         | String                |  Fecha de nacimiento de la persona
 rh                        | String                |  RH de la persona
 respuestaTransaccion      | RespuestaTransaccion  |  Respuesta de la transacción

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
let barcode = "YourBarcode"

 ServiciosOlimpia.sharedInstance.guardarDocumento(tipoDocumento: "CC", barcode: barcode, completionHandler: {(guardarDocumento, error) in
            
//Implementación ...

})
```

[Home](Home)