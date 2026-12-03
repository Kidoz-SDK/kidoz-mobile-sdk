# Changelog

## 11.0.0 - Nov 29, 2026

* Update to Kidoz Android SDK 11.0.0 and Kidoz iOS SDK 11.0.0. The External Dependency Manager pins are now `[11.0.0,12.0.0)` (Android) and, on iOS, the Swift package `kidoz-sdk-swift-package` from 11.0.0 up to the next major, no longer a pod. iOS needs External Dependency Manager 1.2.187 or later with its Swift Package Manager setting on
* Requires iOS 14.0 or higher (KidozSDK 10.1.3 needed 11.0). Unity 6 targets iOS 15.0 by default; older Unity projects may need to raise Target minimum iOS Version
* Add `Kidoz.getPlayerVersion()` and `Kidoz.getPluginVersion()`
* The plugin no longer needs `com.unity.ugui`
* The 3.0.0 mediation adapters require plugin 11.x
* The last packages on CocoaPods, for projects that keep External Dependency Manager's Swift Package Manager setting off: [Kidoz Unity Plugin 11.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Direct/Unity/KidozUnityPlugin.unitypackage), [Kidoz Admob Adapter 3.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Mediation/AdMob%20Adapter/Unity/KidozAdmobAdapter.unitypackage), [Kidoz Applovin Max Adapter 3.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Mediation/AppLovin%20Max%20Adapter/Unity/KidozApplovinAdapter.unitypackage), [Kidoz ironSource Adapter 3.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Mediation/IronSource%20LevelPlay%20Adapter/Unity/KidozIronSourceAdapter.unitypackage). Later versions are Swift packages only

## 10.0.1 - Nov 30, 2025

* Keep plugin GameObject across scenes
  
## 10.0.0 - Jan 6, 2025

* Breaking changes: Refactored and improved ad lifecycle apis and callbacks
* Update Kidoz Android SDK to v10.0.0

## 1.0.0 - Oct 12, 2023

* Breaking changes: Refactored and improved ad lifecycle apis and callbacks
* Update Kidoz Android SDK to v9.0.0
* Update Kidoz iOS SDK to v9.0.1
* Use External Dependency Manager for importing Kidoz SDKs
