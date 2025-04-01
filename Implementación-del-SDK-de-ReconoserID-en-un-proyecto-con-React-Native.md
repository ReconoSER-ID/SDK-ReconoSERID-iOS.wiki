# Implementación del SDK de ReconoserID en un proyecto con React Native



1. **Datos de las maquinas en las que se desarrollo el instructivo.**

   | CARACTERISTICA            | DESCRIPCIÓN                            |
   | ------------------------- | -------------------------------------- |
   | Nombre del modelo         | MacBook Air                            |
   | Identificador del modelo  | MacBookAir10,1                         |
   | Sistema Operativo         | macOS Ventura 13.0.1                   |
   | Chip                      | Apple M1                               |
   | Cantidad total de núcleos | 8 (4 de rendimiento y 4 de eficiencia) |
   | Memoria                   | 8 GB                                   |

   

   | CARACTERISTICA            | DESCRIPCIÓN                            |
   | ------------------------- | -------------------------------------- |
   | Nombre del modelo         | MacBook Pro                            |
   | Identificador del modelo  | MacBookPro15,2                         |
   | Sistema Operativo         | macOS Ventura 13.0.1                   |
   | Chip                      | Intel Core i5                          |
   | Cantidad total de núcleos | 4 (2 de rendimiento y 2 de eficiencia) |
   | Memoria                   | 8 GB                                   |

   

2. **Instalación del IDE Xcode version 13.1 -> 14.1 - configuración del IDE para acceso por linea de comandos**

   <img src="images/image1.png" style="zoom:60%;" /> <img src="images/image2.png" style="zoom:31%;" />   

   

3. **Configuración del entorno para la implementación del proyecto de pruebas.**

   ```bash
   brew install nvm
   mkdir ~/.nvm
   echo "export NVM_DIR=~/.nvm\nsource \$(brew --prefix nvm)/nvm.sh" >> .zshrc
   source .zshrc
   nvm install 16
   brew install watchman
   ```

   ```bash
   npm uninstall -g react-native-cli @react-native-community/cli
   ```

   

4. **Creación del proyecto utilizando la herramienta React Native CLI**

   ```bash
   npx react-native init reconoSerReactNativeTest
   npx react-native run-ios
   ```

   

5. **Configuración del SDK de ReconoserID en el proyecto**

   - Editar el archivo **Podfile** ubicado en la carpete **ios**

     ```sh
     target 'reconoSerReactNativeTest' do
       use_frameworks!: linkage => :static
       pod 'ReconoSerSDK'
     ```

   * Comentar la siguiente linea.

     ```sh
     #:flipper_configuration => FlipperConfiguration.enabled,
     ```

   * Instalar los pods.

     ```bash
     pod install
     ```
     
     

6. **Migración de React Native Objective-C a Swift**

   * Eliminar los siguientes archivos.

     ```bash
     rm AppDelegate.m AppDelegate.h main.m
     ```

   * Crear un nuevo archivo llamado **AppDelegate.swift**![](images/image3.png)

   * Editar el archivo con los siguientes datos.

     ```swift
     //
     //  AppDelegate.swift
     //  reconoSerReactNativeTest
     //
     //
     
     import UIKit
     import React
     
     @UIApplicationMain
     class AppDelegate: UIResponder, UIApplicationDelegate {
     var window: UIWindow?
     var bridge: RCTBridge!
       
       func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
         let jsCodeLocation: URL
         jsCodeLocation = RCTBundleURLProvider.sharedSettings().jsBundleURL(forBundleRoot: "index")
         let rootView = RCTRootView(bundleURL: jsCodeLocation, moduleName: "main", initialProperties: nil, launchOptions: launchOptions)
         let rootViewController = UIViewController()
         rootViewController.view = rootView
         self.window = UIWindow(frame: UIScreen.main.bounds)
         self.window?.rootViewController = rootViewController
         self.window?.makeKeyAndVisible()
        
         return true
       }
     }
     ```

   * Crear un nuevo archivo llamado **reconoSerReactNativeTest-Bridging-Header**![](images/image4.png)

   * Agregar el siguiente bloque de codigo entre **ifndef** y **endif**.

     ```objective-c
     #import <React/RCTBridgeModule.h>
     #import <React/RCTBridge.h>
     #import <React/RCTEventDispatcher.h>
     #import <React/RCTRootView.h>
     #import <React/RCTUtils.h>
     #import <React/RCTConvert.h>
     #import <React/RCTBundleURLProvider.h>
     ```

   * Excluir la arquitectura **arm64**  en los **Pods** para simuladores.

     ![](images/image5.png)

    

   

7. **Prueba del metodo - SolicitudValidaciónEstado del SDK de reconoserID**

   * Editar el archivo **AppDelegate** con el siguiente código, completar los campos con el texto **TEST TEXT** con los datos de la persona que realizara la prueba.

     ```swift
         ReconoSerSDK.configure(guidAgreement: "414bb638-f052-4b67-b8d7-fca55776865c", dataConv: "XXX")
         ReconoSerSDK.configureEnv(environment: .dev)
         
         let request = ValidationRequest(guidConv: "414bb638-f052-4b67-b8d7-fca55776865c",
                                         tipoValidacion: 4,
                                         asesor: "testing",
                                         sede: "931135",
                                         tipoDoc: "CC",
                                         numDoc: "TEST TEXT",
                                         email: "TEST TEXT",
                                         celular: "TEST TEXT",
                                         prefCelular: "57",
                                         usuario: "UsuarioMovil",
                                         clave: "12345678",
                                         infCandidato: nil,
                                         consultaFuentes: true,
                                         ciudadanoData: nil)
         
         ServiciosOlimpia.sharedInstance.validationRequest(request: request) { response, error in
           if error != nil {
               print("Error: \(error!.codigo) - \(error!.descripcion)")
               return
           }
           
           print("RESPONSE: \(response?.toJSON() ?? "")")
         }
     ```

   * Compilar y correr la aplicación, abre el **Log** y revisa los mensajes de respuesta del metodo utilizado.

     ![](images/image6.png)
