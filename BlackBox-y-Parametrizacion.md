```diff
+ Nueva Parametrizacion - SDK 3.1.16+
```      
## Descripción
Este apartado describe cómo customizar el SDK a través de las configuraciones disponibles, puedes adaptar las vistas y elementos visuales del SDK a los requerimientos específicos de tu aplicación.

### ¿Qué es BlackBox?

BlackBox es un flujo unificado que orquesta en un solo proceso la biometría facial y, opcionalmente, la captura de documento, devolviendo un resultado final consolidado. Se utiliza cuando quieres que el SDK maneje internamente la secuencia (tutorial -> captura -> resultado) y la trazabilidad del proceso ("caja negra").

### ¿Cuándo usarlo?

- Cuando el cliente requiere un flujo cerrado (end-to-end) con una única llamada de inicio.
- Cuando se necesita registrar/guardar documento como parte del proceso.
- Cuando se desea aplicar personalización de marca (logo y colores) en todas las pantallas del SDK.

### Datos requeridos (BlackBoxDataIn)

Debes construir el objeto BlackBoxDataIn con la información del asesor, sede, tipo y número de documento, correo, celular y credenciales de servicio. Recomendación: usa los datos reales que vienen del formulario de tu app y NO valores fijos en producción.

### Ejemplo de implementación iOS (Swift)

```diff
let animation = LottieAnimation.named("Loader")
        let tutorialConfig = TutorialConfiguration(animation: animation)

        //Marca Blanca (Colorimetria)
        let customTheme = SDKTheme()
            .setCompanyLogo("Olimpia-IT ")
            .setPrimaryBackgroundColor("("#036A1B ")
            .setSecondaryBackgroundColor("("#01580D ")
            .setPrimaryTextColor("#01580D")
            .setSecondaryTextColor("("#01580D ")
            .setPrimaryButtonColor("#036A1B")
            .setSecondaryButtonColor("#047B28")
            .setSecondaryButtonTextColor("("#036A1B ")

        let identification = UserDefaults.standard.string(forKey: userDocumentKey)?
            .trimmingCharacters(in: .whitespacesAndNewlines) ?? ""

        //Objeto Datos para BlackBox
        let data = BlackBoxDataIn(adviser: "SDK_iOS",
                                  sede: "Sede",
                                  vaidationType: 4,
                                  documenType: "CC",
                                  documenNumber: "12345678",//identification viene del formulario...
                                  email: "dfdf@sdfdf.com",
                                  cellPhone: "123456789",
                                  prefCellPhone: "+57",
                                  user: "usuario",
                                  password: "Contraseña",)
        
        guard let rootViewController = getRootViewController() else {
            DispatchQueue.main.async {
                self.onFaceError?(Message(type: .system(code: MessageType.sdkError)), 0)
            }
            return
        }

//llamado caja negra....
        BlackBoxConfiguration() 
                    .saveDocument(true) // si esta activo se invoca documento en validarBiometria
                    .biometric( //llamado a Biometria Facial
                        BiometricConfiguration()
                            .tutorialConfiguration(tutorialConfig)
                            .enableView(BiometricConfiguration.tutorial, isEnabled: true)
                            .enableView(BiometricConfiguration.preview, isEnabled: true)
                            .enableView(BiometricConfiguration.result, isEnabled: true)
                            .enableAccessibility(true) //lectura de textos...
                            .processTime(30)
                            .attempts(3)
                            .theme(customTheme)
                    )
                    .document( //llamado a Biometria Documento
                        DocumentConfiguration()
                            .enableView(DocumentConfiguration.tutorial, isEnabled: true) //parametrizacion de las vistas
                            .enableView(DocumentConfiguration.preview, isEnabled: true)
                            .enableView(DocumentConfiguration.result, isEnabled: true)
                            .attempts(3) //reintentos
                            .processTime(30) // tiempod e procesamiento
                            .initialTime(5) //tiempo de espera para iniciar captura
                            .theme(customTheme) //customizacion...
                            .enableAccessibility(true) //lectura de textos...
                    )
            .startProcess(from: rootViewController, data: data) {(result, error) in //se inicia todo...
                
                print("[SDK] startProcess invoked. Waiting for response...")
                
                if let error = error {
                    print("[SDK Response] Error received: \(error)")
                    DispatchQueue.main.async {
                        self.onFaceError?(Message(type: .system(code: MessageType.sdkError)), 0)
                    }
                    return
                }
                //Respuesta de BlackBox...
                print("[SDK Response] Result received: \(String(describing: result?.data))")

            }
}
``` 

### Notas importantes

- saveDocument(true): si se activa, el flujo invoca captura de documento dentro del proceso.
- RootViewController: asegúrate de iniciar desde el controller visible (presenting).
- Datos sensibles: user/password deben venir de un mecanismo seguro (Keychain/Remote Config); evita hardcode.
- Accesibilidad: enableAccessibility(true) habilita lectura de textos (VoiceOver/tts) según el SDK.
- Colores/Logo: los nombres deben existir como assets / colores en tu proyecto iOS.

Parámetros de Configuración
---------------------------

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `.theme()` | SDKTheme | Variable | Permite la modificacion del estilo visual del SDK   |
| `.processTime()` | Int | 20 | Tiempo de duración de la validación  |
| `.attempts()` | Int | 3 | Numero de intentos para poder realizar una validación exitosa |
| `.initialTime()` | Int | 0 | Tiempo de espera antes de iniciar |
| `.mode()` | DocumentReaderMode, AVCaptureDevice.Position | Variable | Modo de inicio de escaneo|
| `.enableView()` | String, isEnabled: Bool | Variable | habilita el uso de las vistas auxiliares como tutorial, previsualización, resultado|
| `.tutorialConfiguration()` | TutorialConfiguration | Variable | Configuración de los textos de la vista de tutorial.|
| `.enableAccessibility()` | Boolean | `false` | habilita la opción de Text To Speech sobre los textos de las vistas de Biometría.|