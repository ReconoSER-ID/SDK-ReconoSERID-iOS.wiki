
# Traer Token #

Método para obtener el token, que se necesitará para el consumo de los demás servicios.

```
#!swift

func consultarToken(clientId:String, clientSecret:String, completionHandler: @escaping (HeaderToken?, ErrorEntransaccion?) -> ()) 

```

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
clientId            | String        | SI            | Usuario asociado al token
clientSecret        | String        | SI            | Contraseña asociada al token

## ErrorEntransaccion ##

Modelo que almacena el código y descripción de un error

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 accessToken        | String        | SI            | Token asociado a la cabecera a adjuntar en la consulta de servicios
 identityToken      | String        | SI            | Identificación del token
 refreshToken       | String        | SI            | Valor a refrescar el token (si se desea)
 errorDescription   | String        | SI            | Error en la captura del token
 expiresIn          | String        | SI            | Tiempo de expiración para obtener un nuevo token
 tokenType          | String        | SI            | Tipo de token

### Ejemplo de implementación ###

```
#!swift
let clientId     = "Usuario asociado al token"
let clientSecret = "Contraseña asociada al token"

ServiciosOlimpia.sharedInstance.consultarToken(clientId: clientId, clientSecret:clientSecret, completionHandler: @escaping (HeaderToken?, ErrorEntransaccionApp?) -> ()){
            self.view.hideLoader()
            
//Implementación ...

}
```

[Home](Home)
