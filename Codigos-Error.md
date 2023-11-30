### **Códigos de Error** ###

Si estas llamando métodos UI llegaran en el `onActivityResult` y llegaran en:
* `data.getExtras().get(IntentExtras.ERROR_MSG) //ERROR_MSG`
* `data.getExtras().get(IntentExtras.ERROR_SDK) //ERROR_SDK`

#### Códigos de Error ####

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
Biometrías   | W34       | “Por favor ubicate en un lugar con mayor iluminación e intenta nuevamente”
Biometrías   | 606       | “Por favor ubicate en un lugar con mayor iluminación e intenta nuevamente”
 Biometrías   | 801       | “El objeto de entrada en nulo, por favor revise el objeto enviado”
 Biometrías   | 802       | "El parámetro de entrada (GuidCiudadano) tiene un valor {1} que no se reconoce o está vacío." El parámetro {1} se cambia por el valor enviado en el request
 Biometrías   | 803       | "El parámetro de entrada (Biometria) tiene un valor {1} que no se reconoce o está vacío." El parametro {1} se cambia por el valor enviado en el request
 Biometrías   | 804       | "El parámetro de entrada (Formato) tiene un valor {1} que no se reconoce o está vacío." El parámetro {1} se cambia por el valor enviado en el request
 Biometrías   | 805       | "El parámetro de entrada (TipoBiometia) tiene un valor {1} que no se reconoce o está vacío." El parámetro {1} se cambia por el valor enviado en el request
 Biometrías   | 807       | ¡Lo sentimos! No se detectó un rostro en la foto
Biometrías   | 5001       | Lo sentimos! No se encontro un rostro
Biometrías   | default       | ¡Lo sentimos! No pudimos procesar tu solicitud, inténtalo nuevamente

 Sistema      | S_101     | Exception.Message (Error producido por error no controlado) para el log de trazabilidad
 Sistema      | C_101     | "Usted no tiene permisos sobre este método ({0}), por el convenio que actualmente maneja"
 Sistema             | 100       | Registro {0} actualizado en BD
 Sistema             | 101       | Campo {0} es obligatorio
 Sistema             | 102       | Campo {0} no es válido
 Sistema             | 103       | Campo {0} ya existe
 Sistema              | 104       | Campo {0} no se pudo actualizar en BD
 Sistema              | 105       | {0} activo
 Sistema              | 106       | {0} no está activo
 Sistema              | 121       | {¡Lo sentimos! Ya no tienes más reintentos de validación para tu documento
 Sistema              | 321       | El documento ingresado no es válido
 Sistema       | 311       | "¡Lo sentimos! Haz realizado más del número permitido de transacciones diarias'"
Sistema       | 400       | "Estás realizando un proceso con un número de identificación invalido"
 Sistema       | 500       | "¡Lo sentimos! No pudimos procesar tu solicitud, inténtalo nuevamente"
Sistema              | 809       | ¡Lo sentimos! Superaste el número de intentos permitidos, inténtalo nuevamente
Sistema              | 951       | ¡Lo sentimos! No tiene más reintentos posibles
 Sistema              | 3000       | ¡Lo sentimos! El documento capturado parece ser una fotocopia
 Sistema              | R_99      | "No ha inicializado el convenio"
 Sistema             | R_100     | "No se pudo hacer conexión con el servidor"
 Sistema             | R_101     | "No esta activo el convenio"
 Sistema             | R_102     | "El convenio no tiene habilitado este servicio"
 Sistema             | R_103     | "¡Lo sentimos! superaste los intentos permitidos"
 Sistema             | R_104     | "Error al cargar la imagen"
 Sistema             | R_105     | "Error al guardar la imagen"
 Sistema             | R_106     | "No se pudo procesar la imagen"
 Sistema             | R_107     | "No se encuentra el parametro"
 Sistema             | R_108     | "No se encuentra el parametro guidCiudadano"
 Sistema             | R_109     | "No se encuentra el parametro type document"
 Sistema             | R_110     | "No se encuentra el parametro número documento"
 Sistema             | R_111     | "No cumple el minimo o maximo de longitud"
 Sistema             | R_117     | "¡Lo sentimos! no encontramos información de biometria para tus datos."

[Home](https://github.com/ReconoSER-ID/SDK-ReconoSERID-iOS/wiki)