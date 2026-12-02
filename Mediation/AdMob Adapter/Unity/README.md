# Kidoz AdMob Adapter Unity Package

On iOS the Kidoz Admob Adapter needs Google Mobile Ads Unity Plugin 11.7.0 or later, see [iOS: Swift Package Manager](#ios-swift-package-manager).<BR>
Check out the [AdMob Unity Plugin Documentation](https://developers.google.com/admob/unity/start) for app level integration.

## Integration Steps:

Download and import [KidozAdmobAdapter.unitypackage](/Mediation/AdMob%20Adapter/Unity/KidozAdmobAdapter.unitypackage) into your project's Asset Folder.

## iOS: Swift Package Manager

On iOS the Kidoz SDK and the Kidoz Admob Adapter are Swift packages, so the Google Mobile Ads SDK has to come as one too:
- Google Mobile Ads Unity Plugin 11.7.0 or later, which declares the Google Mobile Ads SDK as a Swift package.
- External Dependency Manager for Unity (EDM4U) 1.2.189 or later, with its Swift Package Manager setting on (the default). See [Getting Started](/Direct/Unity#getting-started) of the Kidoz Unity Plugin.

With an older Google Mobile Ads Unity Plugin, which declares the Google Mobile Ads SDK as a CocoaPod, update it. If you can't, turn EDM4U's Swift Package Manager setting off and stay on the last Kidoz packages on CocoaPods: the [Kidoz Unity Plugin 11.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Direct/Unity/KidozUnityPlugin.unitypackage) and the [Kidoz Admob Adapter 3.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Mediation/AdMob%20Adapter/Unity/KidozAdmobAdapter.unitypackage).

## iOS integration

#### Setting up custom events
Follow instructions on how to [Set Up Custom Events](https://developers.google.com/admob/ios/custom-events/setup#create) on the AdMob dashboard and set up Kidoz's adapter class:
* Set the following full path in the `Class Name` field: </br>
`KidozAdmobAdapter`
* Set the following json string in the `Parameter (optional)` field: </br>
`{"AppID":"publisherId", "Token":"publisherToken"}` <B>*</B>

<B>*</B> Replace `publisherId` and `publisherToken` with the credentials received during [Kidoz's Publisher onboarding](http://accounts.kidoz.net/publishers/register?utm_source=kidoz_github) process.

#### Setting up the SKAdNetwork ID

Please make sure to include the Kidoz ad network ID in your app property list file (Info.plist):

```java
v79kvwwj4g.skadnetwork	
```
For more information, see [Configuring a Source App for SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).

## Android integration

#### Setting up custom events
Follow instructions on how to [Set Up Custom Events](https://developers.google.com/admob/android/custom-events/setup#create) on the AdMob dashboard and set up Kidoz's adapter class:
- Set the following full path in the `Class Name` field: </br>
`net.kidoz.mediation.admob.adapters.KidozAdMobAdapter`

  > Adapter versions before 3.0.0 used `com.kidoz.mediation.admob.adapters.KidozAdMobAdapter`. That name still works but is deprecated — update existing mappings to the new name.

- Set the following json string in the `Parameter (optional)` field: </br>
`{"AppID":"publisherId", "Token":"publisherToken"}`

- Replace `publisherId` and `publisherToken` with the credentials received during [Kidoz's Publisher onboarding](http://accounts.kidoz.net/publishers/register?utm_source=kidoz_github) process.

