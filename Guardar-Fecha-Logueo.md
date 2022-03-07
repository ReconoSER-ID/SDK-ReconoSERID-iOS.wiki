
# Guardar Fecha Logueo #

Método para almacenar la fecha de ingreso a la aplicación de un ciudadano.

```
#!swift

func guardarfechalogueo(guidCiudadano: String, tipoLogueo: Int, completionHandler: @escaping (RespuestaTransaccion?, String?) -> ())

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
ciudadanoGuid	    | String        | SI            | Identificador único del ciudadano
tipologeo	    | String        | SI            | Es el tipo de logueo realizado (//1-Facial, 2-Huella)

# RespuestaTransaccion #

Modelo que almacena el código y descripción de un error

Parámetro             | Tipo               |  Requerido    |  Descripción
--------------------- | ------------------ | ------------- | -------------
RespuestaTransaccion. | Object             | SI            | Objeto que describe si el servicio fue o no consultado

### Ejemplo de implementación ###

```
#!swift

 let guidConvenio = ""
 let tipologeo = ""

ServiciosOlimpia.sharedInstance. guardarfechalogueo(ciudadanoGuid: guidConvenio, tipologeo: tipologeo, completionHandler: {(consultarConvenio, error) in
     
     self.view.hideLoader()
            
//Implementación ...

})
```

[Home](Home)

