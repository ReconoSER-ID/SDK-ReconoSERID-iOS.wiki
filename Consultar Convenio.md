# Consultar Convenio #

Método para consultar si el convenio del cliente se encuentra activo de acuerdo al id suministrado.

```
#!swift

func consultarConvenio(guidConv: String, datosConv: String, completionHandler: @escaping (ConsultarConvenio?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidConv           | String        | SI            | Identificador único de convenio
 datosConv          | String        | SI            | Datos adicionales
 completionHandler  | Callback      | SI            | Retorna un objeto "ConsultarConvenio" o un objeto "ErrorEntransaccion"

# ConsultarConvenio #

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 estadoActivo         | Bool                  |  Estado del convenio
 serviciosConv        | ServiciosConv         |  Servicios del convenio
 respuestaTransaccion | RespuestaTransaccion  |  Respuesta de la transacción  

## serviciosConv ##

Parámetro             | Tipo                  |  Descripción
--------------------- | --------------------- | ------------- 
 idServicio           | Int                   |  Id del servicio
 nombreServicio       | String                |  Nombre del servicio
 tipoServicio         | String                |  Tipo de servicio 
 subtipo              | String                |  Subtipo del servicio 
 nivelCaptura         | Int                   |  Nivel de captura  
 MetodoCaptura        | Int                   |  Identifica forma de captura  
 continuarProceso     | Bool                  |  Si continua al validar
 reintentos           | Int                   |  Número de veces que se puedeintentar  
 esperaReintentos     | Int                   |  Tiempo de espera entre reintento 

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
let guidConvenio = "YourGuidConvenio"
let datosConvenio = "YourDatosConvenio"

ServiciosOlimpia.sharedInstance.consultarConvenio(guidConv: guidConvenio, datosConv: datosConvenio, completionHandler: {(consultarConvenio, error) in
            self.view.hideLoader()
            
//Implementación ...

})
```

[Home](Home)