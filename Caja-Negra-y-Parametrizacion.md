```diff
+ Nueva Parametrizacion - SDK 3.1.0
```      
## Descripción
Este apartado describe cómo customizar el SDK a través de las configuraciones disponibles, puedes adaptar las vistas y elementos visuales del SDK a los requerimientos específicos de tu aplicación.

Parámetros de Configuración
---------------------------

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `.theme()` | SDKTheme | Variable | Permite la modificacion del estilo visual del SDK   |
| `.processTime()` | Int | Variable | Tiempo de duración de la validación  |
| `.attempts()` | Int | Variable | Numero de intentos para poder realizar una validación exitosa |
| `.initialTime()` | Int | Variable | Tiempo de espera antes de iniciar |
| `.mode()` | DocumentReaderMode, AVCaptureDevice.Position | Variable | Modo de inicio de escaneo|
| `.enableView()` | String, isEnabled: Bool | Variable | habilita el uso de las vistas auxiliares como tutorial, previsualización, resultado|
| `.tutorialConfiguration()` | TutorialConfiguration | Variable | Configuración de los textos de la vista de tutorial.|
| `.enableAccessibility()` | Boolean | `false` | habilita la opción de Text To Speech sobre los textos de las vistas de Biometría.|