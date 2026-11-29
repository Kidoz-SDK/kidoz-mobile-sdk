# Changelog

## 11.0.0 - <release date>

* Update to Kidoz Android SDK 11.0.0 and Kidoz iOS SDK 11.0.0. The External Dependency Manager pins are now `[11.0.0,12.0.0)` (Android) and `~> 11.0` (iOS)
* Requires iOS 14.0 or higher (KidozSDK 10.1.3 needed 11.0). Unity 6 targets iOS 15.0 by default; older Unity projects may need to raise Target minimum iOS Version
* Add `Kidoz.getPlayerVersion()` and `Kidoz.getPluginVersion()`
* The plugin no longer needs `com.unity.ugui`
* The 3.0.0 mediation adapters require plugin 11.x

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
