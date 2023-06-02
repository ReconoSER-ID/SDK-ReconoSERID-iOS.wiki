### **Códigos de Error** ###

Si estas llamando métodos UI llegaran en el `onActivityResult` y llegaran en:
* `data.getExtras().get(IntentExtras.ERROR_MSG) //ERROR_MSG`
* `data.getExtras().get(IntentExtras.ERROR_SDK) //ERROR_SDK`

#### Códigos de Error ####

 Servicio           | Código    |  Descripción
------------------- | --------- | ------------- 
 Servicio OTP       | 601       | "El parámetro (DatosOTP) de entrada es obligatorio. Por favor revise el campo (DatosOTP)."
 Servicio OTP       | 602       | "El parámetro de entrada (TipoOTP) tiene un valor {1} que no se reconoce o está vacío." El parametro {1} se cambia por el valor enviado en el request.
 Servicio OTP       | 603       | "El Ciudadano ({0}) no se ha encontrado en la base de datos. Por favor revise el campo GuidCiudadano" El parámetro ({0}) se cambia por el valor enviado en el request.
 Servicio OTP       | 604       | "El parámetro (GuidOTP) de entrada es obligatorio. Por favor revise el campo (GuidOTP)." (DatosOTP)."
 Servicio OTP       | 605       | Ha ocurrido un error en el servidor OTP por favor inténtelo nuevamente. en un momento
 Preguntas Socio demográficas   | 701       | "El parámetro (GuidCiudadano) de entrada es obligatorio. Por favor revise el campo (GuidCiudadano)." 
 Preguntas Socio demográficas   | 702       | "El parámetro (Respuestas) de entrada es obligatorio. Por favor revise el campo (Respuestas)."  
 Preguntas Socio demográficas   | 703       | "El Ciudadano ({0}) no se ha encontrado en la base de datos. Por favor revise el campo GuidCiudadano" El parámetro ({0}) se cambia por el valor enviado en el request.
 Preguntas Socio demográficas   | 704       | “El Ciudadano ({0}) no tiene preguntas socio demográficas registradas.” El parámetro ({0}) se cambia por el valor enviado en el request.
 Preguntas Socio demográficas   | 705       | “El JSON no contiene la estructura requerida”
 Preguntas Socio demográficas   | 706       | “El objeto de entrada es nulo, por favor revise el objeto enviado”
 Preguntas Socio demográficas   | 707       | "El parámetro de entrada (IdCuestionario) tiene un valor {1} que no se reconoce o está vacío." El parametro {1} se cambia por el valor enviado en el request
 Preguntas Socio demográficas   | 708       | "El parámetro de entrada (RegistroCuestionario) tiene un valor {1} que no se reconoce o está vacío." El parametro {1} se cambia por el valor enviado en el request
 Biometrías   | 801       | “El objeto de entrada en nulo, por favor revise el objeto enviado”
 Biometrías   | 802       | "El parámetro de entrada (GuidCiudadano) tiene un valor {1} que no se reconoce o está vacío." El parámetro {1} se cambia por el valor enviado en el request
 Biometrías   | 803       | "El parámetro de entrada (Biometria) tiene un valor {1} que no se reconoce o está vacío." El parametro {1} se cambia por el valor enviado en el request
 Biometrías   | 804       | "El parámetro de entrada (Formato) tiene un valor {1} que no se reconoce o está vacío." El parámetro {1} se cambia por el valor enviado en el request
 Biometrías   | 805       | "El parámetro de entrada (TipoBiometia) tiene un valor {1} que no se reconoce o está vacío." El parámetro {1} se cambia por el valor enviado en el request
 Biometrías   | 807       | La imagen que se está validando no corresponde a una persona.
 Sistema      | S_101     | Exception.Message (Error producido por error no controlado) para el log de trazabilidad
 Sistema      | C_101     | "Usted no tiene permisos sobre este método ({0}), por el convenio que actualmente maneja"
 Sistema             | 100       | Registro {0} actualizado en BD
 Sistema             | 101       | Campo {0} es obligatorio
 Sistema             | 102       | Campo {0} no es válido
 Sistema             | 103       | Campo {0} ya existe
 Sistema              | 104       | Campo {0} no se pudo actualizar en BD
 Sistema              | 105       | {0} activo
 Sistema              | 106       | {0} no está activo
 Sistema              | R_99      | "No ha inicializado el convenio"
 Sistema             | R_100     | "No se pudo hacer conexión con el servidor"
 Sistema             | R_101     | "No esta activo el convenio"
 Sistema             | R_102     | "El convenio no tiene habilitado este servicio"
 Sistema | R_103 | "Se ha producido un error" 
 Sistema             | R_104     | "Error al cargar la imagen"
 Sistema             | R_105     | "Error al guardar la imagen"
 Sistema             | R_106     | "No se pudo procesar la imagen"
 Sistema             | R_108     | "El tiempo de espera de detección biométrica falló" 
 Sistema             | R_109     | "ReconoSer SDK no ha sido configurado" 
 Sistema | R_114 | "No hay similitud en la información procesada" 
 Sistema | R_115 | "Ha superado el tiempo límite para escanear el barcode" 
 Sistema | R_116 | "No se ha identificado el barcode" 
 Sistema | R_117 | "Error en los datos del Request" 

[Home](https://github.com/ReconoSER-ID/SDK-ReconoSERID-iOS/wiki)