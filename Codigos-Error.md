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
Sistema      | 100       | Registro {0} actualizado en BD
 Sistema      | 101       | Campo {0} es obligatorio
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
 Sistema             | R_103     | "Se ha presentado un error desconocido" 
 Sistema             | R_104     | "Error al cargar la imagen"
 Sistema             | R_105     | "Error al guardar la imagen"
 Sistema             | R_106     | "No se pudo procesar la imagen"
 Sistema             | R_107     | "No se encuentra el parametro"
 Sistema             | R_108     | "Se ha excedido el tiempo de espera" 
 Sistema             | R_109     | "El SDK no se encuentra configurado" 
 Sistema             | R_110     | "No se encuentra el parametro número documento"
 Sistema             | R_111     | "No cumple el minimo o maximo de longitud"
 Sistema | R_114 | "No existe similitud en la información procesada" 
 Sistema | R_115 | "Se ha excedido el tiempo de espera para el escaneo del código de barras" 
 Sistema | R_116 | "No se ha detectado el código de barras" 
 Sistema             | R_117     | "Error en los datos de la solicitud" 
 Sistema             | R_118     | "No se han otorgado los permisos de la cámara" 
 Sistema | R_119 | "La cámara no se encuentra disponible" 
 Sistema | R_120 | "Se ha presentado un error en la cámara" 
 Sistema | R_121 | "La operación ha sido cancelada por el usuario" 

#### SOLICITUD VALIDACION ESTADO ####

 Servicio           | Código    |  Descripción
------------------- | --------- | ------------- 
 Sistema             | 310 | Descripción Convenio no encontrado.
 Sistema             | 311 | El usuario ha realizado más del número permitido de transacciones diarias.
 Sistema             | 312 | El usuario ha realizado más del número permitido de transacciones mensuales.
 Sistema             | 313 | Las transacciones se agotaron para este convenio o este usuario.
 Sistema             | 314 | Tipo de documento no encontrado.
 Sistema             | 315 | El convenio no posee permisos para el método SolicitudValidacion.
 Sistema             | 316 | El usuario ({Usuario}) no posee permisos para el método SolicitudValidacion.
 Sistema             | 317 | Servicio ANI no está disponible.
 Sistema             | 318 | Documento no encontrado en ANI.
 Sistema             | 319 | Formato número de documento invalido.
 Sistema             | 320 | El número de Documento es Invalido.
 Sistema             | 321 | El documento ingresado no es válido, el mismo se encuentra cancelado.
 Sistema             | 322 | El ciudadano no es válido.
 Sistema             | 323 | Error al crear ciudadano.
 Sistema             | 324 | El ciudadano no está Activo.
 Sistema             | 325 | No fue posible consultar la base de datos de Rostros.
 Sistema             | 326 | No fue posible generar el proceso. Intente nuevamente.
 Sistema             | 327 | Error WhatsApp Servicie.
 Sistema             | 328 | Formato no valido para el célular indicado.
 Sistema             | 329 | Formato no valido para el correo indicado.
 Sistema             | 330 | El documento no puede ser mayor a los 3 mil millones.
 Sistema             | 331 | Ocurrió un problema al consumir ANI.
 Sistema             | 332 | Prefijo celular no permitido para este convenio.
 Sistema             | 333 | Error Interno del Servicio ANI.
 Sistema             | 334 | El documento es requerido
 Sistema             | 335 | El documento debe contener entre 5 y 10 caracteres
 Sistema             | 336 | El documento debe contener únicamente números
 Sistema             | 337 | El código de la aplicación es requerida
 Sistema             | 338 | El código de la aplicación no coincide con las registradas, o no se encuentra activa
 Sistema             | 339 | El código de respuesta ANI no se encuentra parametrizado
 Sistema             | 341 | No se encuentra el código de vigencia del documento consultado
 Sistema             | 342 | Los parametros de conexión con el servicio ANI no se encuentran
 Sistema             | 343 | No fue posible crear la solicitud al ANI
 Sistema             | 344 | La respuesta de la registraduria esta vacia
 Sistema             | 345 | La respuesta no contiene la cabecera de estado de la misma
 Sistema             | 346 | No fue posible leer la respuesta del servicio
 Sistema             | 347 | La respuesta del ANI asociada al documento tiene un estado invalido
 Sistema             | 348 | La respuesta del ANI asociada al documento no puede estar vacia
 Sistema             | 349 | El usuario es incorrecto
 Sistema             | 350 | El usuario no es valido
 Sistema             | 351 | El usuario no se encuentra en el sistema
 Sistema             | 352 | Las credenciales no son validas
 Sistema             | 353 | El tipo de documento no es soportado
 Sistema             | 354 | El usuario no tiene habilitado la consulta de datos adicionales.
 Sistema             | 355 | No fue posible crear la solicitud de servicio
 Sistema             | 356 | No fue posible actualizar la solicitud de servicio
 Sistema             | 357 | No fue posible consultar el código de respuesta del ANI
 Sistema             | 358 | No fue posible consultar el documento
 Sistema             | 359 | No fue posible consultar el código de vigencia
 Sistema             | 360 | No fue posible crear la solicitud de consulta a la registraduria
 Sistema             | 361 | No fue posible actualizar la solicitud de consulta a la registraduria
 Sistema             | 362 | No fue posible crear la respuesta de la registraduria
 Sistema             | 999 | Error no parametrizado o no encontrado en la lista.


#### GUARDAR BIOMETRIA ####

 Servicio           | Código    |  Descripción
------------------- | --------- | ------------- 
Sistema             | 100 | Ciudadano no encontrado.
Sistema             | 101 | Ocurrió un error al validar la Biometría, Contacte con el administrador.
Sistema             | 103 | El proceso no se encontró.
Sistema             | 104 | El convenio no existe.
Sistema             | 105 | Las transacciones se agotaron para este convenio o este usuario.
Sistema             | 108 | No se ha definido un score para validación rostro documento.
Sistema             | 110 | Servicio AntiSpoofing no encontrado.
Sistema             | 111 | Error al obtener el token de AntiSpoofing.
Sistema             | 112 | Error en el proceso de leer y validar la imagen o el video real.
Sistema             | 113 | Error al guardar el log de la validación de antiSpoofing
Sistema             | 114 | Error en el servicio de validación de antiSpoofing
Sistema             | 115 | La imagen no corresponde a una persona real.
Sistema             | 116 | La imagen no es un rostro o hay más de uno, Biometría no es válida.
Sistema             | 117 | Error al intentar guardar los datos de biometría.
Sistema             | 118 | Servicio del ciudadano no se pudo actualizar en base de datos.
Sistema             | 600 | No se detecta un rostro en la imagen, reintente nuevamente.
Sistema             | 620 | Error interno.
Sistema             | 601 | Los niveles de luz son demasiado altos, por favor ubíquese en un lugar con una iluminación adecuada y reintente nuevamente.
Sistema             | 602 | Los niveles de luz son demasiado bajos, por favor ubíquese en un lugar con una iluminación adecuada y reintente nuevamente.
Sistema             | 603 | Por favor ubíquese preferiblemente en un lugar con fondo claro y reintente nuevamente.
Sistema             | 604 | Por favor ubíquese en un lugar con mejor iluminación y reintente nuevamente.
Sistema             | 605 | Evite fotos a contraluz o con sobreexposición a la misma, reintente nuevamente.
Sistema             | 606 | No se detecta un rostro en la imagen, reintente nuevamente.
Sistema             | 607 | Imagen desenfocada o con poca nitidez, reintente nuevamente.
Sistema             | 608 | La cara está muy lejos o muy cerca, por favor tome distancia con la cámara o acérquela un poco.
Sistema             | 609 | la imagen no tiene una buena resolución.
Sistema             | 610 | El rostro esta de perfil, por favor tomar la foto con la cara de frente a la cámara.
Sistema             | 611 | El rostro no está centrado.
Sistema             | 999 | Error no controlado
Sistema             | 809 | No tiene más reintentos posibles


#### VALIDAR BIOMETRIA ####

 Servicio           | Código    |  Descripción
------------------- | --------- | ------------- 

Sistema             |esValido | Resultado es “false”


#### GUARDARDOCUMENTO AMBASCARAS ####

 Servicio           | Código    |  Descripción
------------------- | --------- | ------------- 
Sistema             |100 | Ciudadano no encontrado.
Sistema             |101 | Ocurrió un error al validar la Biometría, Contacte con el administrador.
Sistema             |103 | El proceso no se encontró.
Sistema             |104 | El convenio no existe.
Sistema             |105 | Las transacciones se agotaron para este convenio o este usuario.
Sistema             |108 | No se ha definido un score para validación rostro documento.
Sistema             |111 | Error al obtener el token de AntiSpoofing.
Sistema             |117 | Error al intentar guardar los datos de biometría.
Sistema             |800 | Ocurrió un error inesperado.
Sistema             |801 | No fue posible identificar un rostro en el documento.
Sistema             |802 | No fue posible leer la información del documento (OCR).
Sistema             |803 | Error de validación tipo de documento no válido.
Sistema             |804 | Error de validación documento no válido para Nacionalidad.
Sistema             |805 | No fue posible leer los nombres en el documento.
Sistema             |806 | No fue posible leer el número de documento.
Sistema             |807 | Error de validación en la fecha de Expedición
Sistema             |808 | Error de validación en la fecha de Vencimiento
Sistema             |809 | No tiene más reintentos posibles
Sistema             |810 | Error de validación en la fecha de Nacimiento
Sistema             |811 | El documento no tiene la calidad suficiente, intente nuevamente.
Sistema             |812 | Error de validación cédula extranjera para País.
Sistema             |813 | Error de validación cédula extranjera para Fechas.
Sistema             |814 | Documento expiró.
Sistema             |815 | Error de validación cédula extranjera para Edad.
Sistema             |816 | Error de lectura para pasaporte (OCR).
Sistema             |817 | Error de validación Pasaporte para País.
Sistema             |818 | Error de validación Pasaporte para Fechas.
Sistema             |819 | Error de validación Pasaporte para Edad.
Sistema             |821 | No fue posible leer las fechas en el documento.
Sistema             |822 | No fue posible leer los apellidos en el documento.
Sistema             |823 | Error de validación documento no válido para Edad.
Sistema             |824 | Error de validación, Id no encontrado.
Sistema             |825 | Error de validación, Clave de elector no encontrada.
Sistema             |826 | Error de validación, Número Ocr no encontrado.
Sistema             |827 | Error de validación, Fecha de registro no encontrada.
Sistema             |828 | No fue posible leer la información del documento (Barcode).
Sistema             |830 | No existe una imagen para validar que corresponda a la persona.
Sistema             |820 | El documento no supero los filtros de seguridad.
Sistema             |3000 | El documento capturado corresponde a una fotocopia, reintente nuevamente.
Sistema             |3001 | Error al validar la calidad del documento.
Sistema             |5000 | Extensión de archivo no valida
Sistema             |5001 | No fue posible identificar un rostro en el documento.
Sistema             |5003 | Ocurrió un error en el módulo de calidad de documento.


## **Warning o mensajes de advertencia** ##

 Servicio           | Código    |  Descripción
------------------- | --------- | ------------- 
Biometrías          | default   | ¡Lo sentimos! No pudimos procesar tu solicitud, inténtalo nuevamente
Sistema             |951        | No tiene más reintentos posibles
Sistema             |952        | Validación enviada a central forense.


[Home](https://github.com/ReconoSER-ID/SDK-ReconoSERID-iOS/wiki)