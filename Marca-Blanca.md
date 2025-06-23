
```diff
+ Nueva Marca Blanca - SDK 3.1.0
```
Este apartado describe cómo customizar el SDK para ajustarse a la colorimetría y estilo visual de tu desarrollo. A través de las configuraciones disponibles, puedes adaptar las vistas y elementos visuales del SDK a los requerimientos específicos de tu aplicación.

## **Puntos que se pueden customizar:** 
1. Cambio de color de botones primarios y secundarios.

2. Cambio de color del texto de los botones primarios y secundarios.

3. Cambio de color de Textos primarios y secundarios.

4. Cambio de Color de fondo primarios y secundarios.

5. Cambio de color de fondo de los diálogos.

6. Cambio de color primario y secundario del formulario. 

7. Cambio del color de los iconos.

8. Cambio de logo:
Permite sustituir el logo por una imagen personalizada.

## **Consideraciones a tener en cuenta:** 
* No se permite el cambio del tipo de fuente: El SDK usa fuentes predeterminadas y no permite modificarlas.
* No se permite cambiar el fondo de la Vista de Cámara: El fondo de la Vista de Cámara (tanto en documento como en facial) permanecerá blanco en todo momento.

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso a los métodos de `BiometricConfiguration` y `DocumentConfiguration` los cuales cuentan con el método encadenado `theme` y este recibe un objeto de tipo `SDKTheme`
```swift
BiometricConfiguration().theme(SDKTheme())
DocumentConfiguration().theme(SDKTheme())
```
**el objeto `SDKTheme` recibe los siguientes parámetros:**

>cada vista recibe los colores en formato `Hexadecimal` diferenciando los colores de modo claro y oscuro con este formato `#FFFFFF-#001F2A` y para la imágenes es un String Path separado por una coma para diferenciar el logo en modo claro y oscuro.

* setPrimaryTextColor(String)
* setSecondaryTextColor(String)
* setPrimaryBackgroundColor(String)
* setSecondaryBackgroundColor(String)
* setPrimaryButtonColor(String)
* setSecondaryButtonColor(String)
* setPrimaryButtonTextColor(String)
* setSecondaryButtonTextColor(String)
* setDialogBackgroundColor(String)
* setFormPrimaryBackgroundColor(String)
* setFormSecondaryBackgroundColor(String)
* setIconColor(String)
* setCompanyLogo(String)

>Advertencia:
> 
> En caso de que alguno de estos valores no se pasen, se utilizará el valor por defecto establecido en el SDK. Además.

=================================================
=================================================

```diff
****
- Anterior - Marca Blanca - SDK <3.0.3
```
  

Este apartado describe cómo customizar el SDK para ajustarse a la colorimetría y estilo visual de tu desarrollo. A través de las configuraciones disponibles, puedes adaptar las vistas y elementos visuales del SDK a los requerimientos específicos de tu aplicación.

## Puntos que se pueden customizar por vista:
  

### 1. Cambio de color de botones primarios y secundarios por vista:
Permite personalizar los colores de los botones, tanto primarios como secundarios, de acuerdo con la vista actual.
  

### 2. Cambio de logo por vista:
Permite sustituir el logo por una imagen personalizada en cada vista.
  

### 3. Cambio de color de texto en mensajes por vista:
Puedes personalizar el color del texto en los mensajes de las vistas.
  

### 4. Cambio de tamaño de letra de los textos por vista:
Se puede ajustar el tamaño de la tipografía de los textos en cada vista del SDK.
  

## Consideraciones a tener en cuenta:
- **No se permite el cambio del tipo de fuente**: El SDK usa fuentes predeterminadas y no permite modificarlas.
- **No se permite cambiar el fondo de la Vista de Cámara**: El fondo de la Vista de Cámara (tanto en documento como en facial) permanecerá blanco en todo momento.


## **Pasos para la implementación:**

1.  importar el SDK
```swift
    import ReconoSerSDK
```    

2.  desde la intancia del SDK llamar el metodo `customViews` el cual recibe un objeto de tipo `CustomViewsModel`
```swift
    ReconoSerSDK.customViews(params: CustomViewsMoldel())
```  

**el objeto `CustomViewsModel` recibe los siguentes parametros:**

>cada vista recibe los colores en formato `Hexadecimal` y los logos tipo `UIImage` con las dimensiones `(188 x 41) pixeles`

*   documentScannerView `(DocumentScannerView)`: Personalización de la vista del escáner de documentos.
*   documentTutorialView `(DocumentTutorialView)`: Personalización de la vista del tutorial de documentos.
*   documentPreviewView `(DocumentPreviewView)`: Personalización de la vista previa del documento.
*   aTDPView `(ATDPView)`: Personalización de la vista ATDP.
*   biometricTutorialView `(BiometricTutorialView)`: Personalización de la vista tutorial de biometría.
*   biometricPreviewView `(BiometricPreviewView)`: Personalización de la vista previa biométrica.
*   biometricReaderView `(BiometricReaderView)`: Personalización de la vista del lector biométrico.

>Advertencia:

>Los valores proporcionados en los parámetros pueden ser nil. En caso de que alguno de estos valores se pase como nil, se utilizará el valor por defecto establecido en el SDK. Además, las pantallas DocumentScannerView y BiometricReaderView mantendrán el fondo por defecto del SDK.


### **Implementación y ejemplo:**

```swift
    ReconoSerSDK.customViews(
                params:CustomViewsMoldel(
                    documentScannerView: 
                        CustomDocumentScannerView(
                        logo: UIImage(named: "logo"),
                        descriptionLabelTextColor: "#ffff00",
                        timerLabelTextColor: "#00FF00",
                        titleLabelTextColor: "#E81416"),
                    
                    documentTutorialView: 
                        CustomDocumentTutorialView(
                            logo: UIImage(named: "logo"),
                            titleLabelTextColor: "#E81416",
                            buttonTextColor: "#ffffff",
                            buttonColor: "#E81416"),
                    
                    documentPreviewView: 
                        CustomDocumentPreviewView(
                            logo: UIImage(named: "logo"),
                            titleLabelTextColor: "#E81416",
                            retryButtonTextColor: "#00FF00",
                            retryButtonColor: "#ffff00" ,
                            continueButtonTextColor: "#ffffff",
                            continueButtonColor: "#E81416"),
                    
                    biometricTutorialView: 
                        CustomBiometricTutorialView(
                            titleTextColor: "#E81416",
                            titleTextSize: 10,
                            requirementsTitleTextColor: "#ffff00",
                            continueButtonTextColor: "#ffffff",
                            continueButtonColor: "#E81416"),
                    
                    biometricPreviewView: 
                        CustomBiometricPreviewView(
                            titleLabelTextColor: "#E81416"),
                    
                    biometricReaderView: 
                        CustomBiometricReaderView(
                            logo: UIImage(named: "logo"),
                            infoLabelTextColor: "#00FF00",
                            infoLabelTextSize: 10))
            )
``` 