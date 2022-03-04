### **Comparar Rostros** ###

Método para comparar los rostros de un ciudadano que se encuentre en bases de datos.

```
#!java

public void getCompararionFace(@NotNull DataComparisonFace dataComparisonFace, @NotNull CallbackReconoserComparasion listener)
```

```
#!Kotlin

fun getCompararionFace(dataComparisonFace : DataComparisonFace, listener: CallbackReconoserComparasion)
```

Parametros de entrada 

#### Parámetros ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 DataComparisonFace   | Object        | SI            | Object con parámetros requeridos
 CallbackReconoserComparasion | Callback      | SI            | Retorna un RespondLogMobileResult


## Parámetros DataComparisonFace ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidConvenio       | String        | SI            | Identificación único del convenio
 rostro1            | String        | SI            | Valor en base64 del ciudadano1
 formato1           | String        | SI            | Formato de la imagen capturada (PNG_B64 o JPG_B64)
 rostro2            | String        | SI            | Valor en base64 del ciudadano2
 formato2           | String        | SI            | Formato de la imagen capturada (PNG_B64 o JPG_B64)
 ciudadanoGuid      | String        | SI            | Identificación único del ciudadano
 procesoConvenioGuid | String       | SI            | Identificación único del proceso del convenio

```
#!java

public DataValidateFace (String guidConvenio,      //Identificación único del convenio
                   String rostro1,                 //Valor en base64 del ciudadano1
                   String formato1,                //Formato de la imagen capturada (PNG_B64 o JPG_B64)
                   String rostro2,                 //Valor en base64 del ciudadano2
                   String formato2,                //Formato de la imagen capturada (PNG_B64 o JPG_B64)
                   String ciudadanoGuid,           //Identificación único del ciudadano
                   String procesoConvenioGuid)     //Identificación único del proceso del convenio
```

```
#!Kotlin

fun DataValidateFace(guidConvenio : String,    //Identificación único del convenio
               rostro1 : String,               //Valor en base64 del ciudadano1
               formato1 : String,              //Formato de la imagen capturada (PNG_B64 o JPG_B64)
               rostro2 : String,               //Valor en base64 del ciudadano2
               formato2 : String,              //Formato de la imagen capturada (PNG_B64 o JPG_B64)
               ciudadanoGuid : String,         //Identificación único del ciudadano
               procesoConvenioGuid : String)   //Identificación único del proceso del convenio            
```

y devuelve la clase RespondComparasionFace

#### Parámetros RespondComparasionFace ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 code               | Integer       | Código asociado a la consulta del servicio
 codeName           | String        | Descripción asociada a la consulta del servicio
 Data               | Object        | Objeto que contiene la comparación entre los rostros
 RespuestaTransaccion| Object       | Objeto que describe si el servicio fue o no consultado


#### Parámetros Data ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 esValido           | Boolean       | Boolean que indica si es valido el resultado
 provider           | String        | Proveedor de la consulta de la imagen
 resultado          | String        | Resultado de la consulta de la imagen
 score              | Double        | Puntaje de la consulta de la imagen

```
#!java

public RespondComparasionFace(code int, codeName String,  data Data, respuestaTransaccion RespuestaTransaccion)
```

```
#!Kotlin

fun RespondComparasionFace(code: Integer, codeName: String, data: Data, respuestaTransaccion : RespuestaTransaccion)
```

ej:

```
#!java

DataComparisonFace dataCompare = new DataComparisonFace();
        dataCompare.setGuidConvenio(guidConvenio);
        dataCompare.setRostro1(rostro1);
        dataCompare.setFormato1(formato1);
        dataCompare.setRostro1(rostro2);
        dataCompare.setFormato1(formato2);
        dataCompare.setCiudadanoGuid(ciudadanoGuid);
        dataCompare.setProcesoConvenioGuid(procesoConvenioGuid);

        ServicesOlimpia.getInstance().getCompararionFace(dataCompare, new OlimpiaInterface.CallbackReconoserComparasion() {
            @Override
            public void onSuccess(RespondComparasionFace respondComparasionFace) {
                // Implementación
            }

            @Override
            public void onError(RespuestaTransaccion respuestaTransaccion) {
                // Implementación
            }
        });
```

```
#!Kotlin

DataComparisonFace dataCompare = DataComparisonFace()
        dataCompare.guidConvenio(guidConvenio)
        dataCompare.rostro1(rostro1)
        dataCompare.formato1(formato1)
        dataCompare.rostro2(rostro2)
        dataCompare.formato2(formato2)
        dataCompare.ciudadanoGuid(ciudadanoGuid)
        dataCompare.procesoConvenioGuid(procesoConvenioGuid)

      
            ServicesOlimpia.getInstance()
                .getCompararionFace(dataComparisonFace, object : CallbackReconoserComparasion {
                    override fun onSuccess(respondComparasionFace: RespondComparasionFace) {
                        // Implementación 
                    }

                    override fun onError(respuestaTransaccion: RespuestaTransaccion) {
                        // Implementación 
                    }
                })
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Servicios)