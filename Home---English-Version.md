** **ReconoSerSdk** ?

SDK for facial recognition and scanning in obverse and reverse mode for citizenship cards. Contains native iOS SDK, integration example and documentation.

## **Requirements** ##

* SDK can be implemented on iOS 12 or higher.
* You must add Firebase to your application, if you haven't done it yet please check the [documentation](https://firebase.google.com/docs/ios/setup)

### Steps to integrate with CocoaPods ###

* Include the following libraries in your Podfile:

```
#!podfile
# Uncomment the next line to define a global platform for your project
platform :ios, '12.0'
source 'https://github.com/CocoaPods/Specs.git'

target 'YourReconoSerApp' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!
  
  # Pods for YourReconoSerApp
  pod 'ReconoSer' pod
  ...
```

### Steps for integration into the project ###

```
// AppDelegate.swift
import UIKit
import Firebase
import ReconoSerSDK
...

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        FirebaseApp.configure()
        ReconoSerSDK.configure(guidAgreement: "Your Convention Guid here", dataConv: "XXX")
        return true
    }
```

## **Methods** ##

### To start the scanning processes
1. [Biometric Reader](Biometric-Reader)
2. [Citizenship Colombian Card](Citizenship-Colombian-Card)
3. [Barcode Reader](Barcode-Reader)

### Services

* [Consult Agreement](Consult-Agreement)
* [Send OTP](Send-OTP)
* [Validate OTP](Validate-OTP)
* [Save Citizen](Save-Citizen)
* [Citizen Query](Citizen-Query)
* [Save Biometrics](Save-Biometrics)
* [Validate Biometrics](Validate-Biometrics)
* [Request demographic questions](Request-demographic-questions)
* [Validate demographic questions](Validate-demographic-questions)
* [Save Document](Save-Document)
* [Save error log](Save-error-log)

## **Errors** ##
* [Consult Agreement](Consult-Agreement)