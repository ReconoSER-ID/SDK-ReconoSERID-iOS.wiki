# Solicitud Validación Estado #

Método para generar o actualizar una solicitud de validación.

```swift
#!swift

public func validationRequest(request: ValidationRequest, completionHandler: @escaping (ValidationResponse?, ErrorEntransaccion?) -> ())

```

## Parámetros ##

| Parámetro                   | Tipo   | Requerido | Descripción                                                 |
| --------------------------- | ------ | --------- | ----------------------------------------------------------- |
| ValidationRequest           | Object | SI        | Objeto asociado a la creación de la solicitud de validación |
| CallbackSolicitudValidación | Object | SI        | Retorna un ValidationResponse y ErrorEntransaccion          |


# Parámetros ValidationRequest #

| Parámetro            | Tipo   | Requerido | Descripción                                                  |
| -------------------- | ------ | --------- | ------------------------------------------------------------ |
| guidConv             | String | SI        | Identificador único de convenio                              |
| tipoValidacion       | Int    | SI        | Notificación al ciudadano (1: Ninguno, 2: Correo, 3: SMS, 4: Ambos) |
| asesor               | String | SI        | Nombre del asesor que se entregó con las credenciales del convenio |
| sede                 | String | SI        | Código de sede que se entregó con las credenciales del convenio |
| tipoDoc              | String | SI        | Tipo de documento del ciudadano al que se realiza la validación( CURP – Credencial para votar (INE), PPM - Pasaporte ) |
| numDoc               | String | SI        | Número de documento del ciudadano al que se realiza la validación |
| email                | String | Opcional  | Es donde llegara el link de validación de acuerdo a la opción seleccionada en tipo de parámetro |
| celular              | String | Opcional  | Es donde llegara el link de validación de acuerdo a la opción seleccionada en tipo de parámetro |
| prefCelular          | String | Opcional  | Prefijo del país del solicitante (ej: Colombia = 57, España = 34, USA = 1) |
| usuario              | String | SI        | Usuario del asesor que se entregó con las credenciales del convenio |
| clave                | String | SI        | Clave del asesor que se entregó con las credenciales del convenio |
| infCandidato         | String | Opcional  | Información de la compañia asociada, debe ir así: "{\"company\":\"companyName\"}", |
| consultaFuentes      | Bool   | SI        | Habilita o Deshabilita la consulta a fuentes abiertas por proceso |
| validarProcesoActivo | Bool   | Opcional  | Valida que no exista un proceso abierto - default = false    |
| ciudadanoData        | Object | Opcional  | Es opcional y se utiliza para actualizar los nombres, apellidos y fechas de los tipos de documento con los que no se cuente con la posibilidad de traer esa data |

# Parámetros  CiudadanoData #

| Parámetro       | Tipo   | Requerido | Descripción                         |
| --------------- | ------ | --------- | ----------------------------------- |
| fechaExpDoc     | String | SI        | Fecha de expedición del documento   |
| fechaNac        | String | SI        | Fecha de nacimiento del solicitante |
| primerApellido  | String | SI        | Primer apellido del solicitante     |
| primerNombre    | String | SI        | Primer nombre del solicitante       |
| segundoApellido | String | SI        | Segundo apellido del solicitante    |
| segundoNombre   | String | SI        | Segundo nombre del solicitante      |

# Parámetros  ErrorEntransaccion #

| Parámetro   | Tipo   | Requerido | Descripción                |
| ----------- | ------ | --------- | -------------------------- |
| codigo      | String | SI        | Código del error           |
| descripcion | String | SI        | Descripción del error      |
| data        | Object | SI        | Datos en detalle del error |

# Parámetros  ErrorResponse (data) #

| Parámetro | Tipo   | Requerido | Descripción                |
| --------- | ------ | --------- | -------------------------- |
| Data      | String | SI        | Datos del error            |
| Code      | String | SI        | Código del error           |
| CodeName  | Object | SI        | Nombre del codigo de error |

# Parámetros  DataError (Data) #

| Parámetro | Tipo   | Requerido | Descripción       |
| --------- | ------ | --------- | ----------------- |
| Mesage    | String | SI        | Mensaje del error |

# Parámetros  ValidationResponse #

| Parámetro | Tipo   | Descripción                                     |
| --------- | ------ | ----------------------------------------------- |
| code      | Int    | Código asociado a la consulta del servicio      |
| data      | Object | Objeto que contiene la solicitud del ciudadano  |
| codeName  | String | Descripción asociada a la consulta del servicio |

# Parámetros Data #

| Parámetro           | Tipo   | Descripción                                           |
| ------------------- | ------ | ----------------------------------------------------- |
| procesoConvenioGuid | String | Identificador del proceso                             |
| url                 | String | Ruta de para la validación                            |
| estadoProceso       | Int    | Devuelve 1- si es enrolamiento y 2 – si es validación |
| guidCiudadano       | String | Identificador del ciudadano                           |

### Ejemplo de implementación ###

```swift
#!swift
        	let request = ValidationRequest(guidConv: "guidConv",
                                            tipoValidacion: "4",
                                            asesor: "asesor",
                                            sede: "sede",
                                            tipoDoc: "tipoDoc",
                                            numDoc: "numDoc",
                                            email: nil,
                                            celular: nil,
                                            prefCelular: "prefCelular",
                                            usuario: "usuario",
                                            clave: "clave",
                                            infCandidato: nil,
                                            consultaFuentes: true,
                                            ciudadanoData: nil)
            
            ServiciosOlimpia.sharedInstance.validationRequest(request: request) { response, error in
                //Implementación
            }
```

[Home](Home)