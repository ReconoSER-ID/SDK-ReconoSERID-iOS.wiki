    
```diff
- Proximamente Marca Blanca
  

```
Este apartado describe cómo customizar el SDK para ajustarse a la colorimetría y estilo visual de tu desarrollo. A través de las configuraciones disponibles, puedes adaptar las vistas y elementos visuales del SDK a los requerimientos específicos de tu aplicación.
  

## **Puntos que se pueden customizar:** 
1. Cambio de color de botones primarios y secundarios.
  

2. Cambio de color del texto de los botones promarios y secundarios.
  

3. Cambio de color de Textos primarios y secundarios.
  

4. Cambio de Color de fondo primarios y secundarios.
  

5. Cambio de color de fondo de los dialogos.
  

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
2. al importar el SDK se tiene acceso a los metodos de `BiometricConfiguration` y `DocumentConfiguration` los cuales cuentan con el metodo encadenado `theme` y este recibe un objetedo de tipo `SDKTheme`
```swift
BiometricConfiguration().theme(SDKTheme())
DocumentConfiguration().theme(SDKTheme())
```
**el objeto `SDKTheme` recibe los siguentes parametros:**
  
>cada vista recibe los colores en formato `Hexadecimal` diferenciando los colores de modo claro y oscuro con este formato `#FFFFFF-#001F2A` y para la imagenes es un String Path separado por una coma para direncial el logo en modo claro y oscuro. 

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
 