# Kidoz Unity Plugin

## Requirements
- Android API level 21 or higher
- iOS 14.0 or higher. Unity 6 targets iOS 15.0 by default; in older Unity versions raise **Player Settings > iOS > Target minimum iOS Version** to 14.0 or higher.

## Getting Started:

If you don't have the [External Dependency Manager for Unity (EDM4U)](https://github.com/googlesamples/unity-jar-resolver) already integrated in your project, download and import version 1.2.189 or later from its [releases](https://github.com/googlesamples/unity-jar-resolver/releases) into your project. AppLovin MAX needs 1.2.189 or later: with an older version its AppLovin SDK isn't embedded in the app and the app crashes at launch.

The Kidoz iOS SDK is a Swift package only, so keep EDM4U's Swift Package Manager setting on (the default, under **Assets > External Dependency Manager > iOS Resolver > Settings**). The last Kidoz SDK version on CocoaPods is 11.0.0: if you have to keep the setting off, stay on the [11.0.0 plugin package that uses it](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Direct/Unity/KidozUnityPlugin.unitypackage).

Google has deprecated EDM4U (its repository is archived) in favor of Unity's own [External Dependency Manager](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.1/manual/index.html) package (`com.unity.external-dependency-manager` 2.x, Unity 2022.3 and later). It reads the same dependency files, but the Kidoz packages are tested with EDM4U, so use EDM4U 1.2.189 or later for now, and keep only one of the two dependency managers in your project.

Download and import [KidozUnityPlugin.unitypackage](/Direct/Unity/KidozUnityPlugin.unitypackage) into your project's Asset Folder.



## Sample App

The [SampleApp](/Direct/Unity/SampleApp) project (Unity 2021.3) holds only the sample's own scenes and scripts, so it reports compile errors until the plugin is in: when Unity offers Safe Mode on first open, choose **Ignore**. Then import:
1. The [External Dependency Manager for Unity (EDM4U)](https://github.com/googlesamples/unity-jar-resolver/releases), version 1.2.189 or later.
2. [KidozUnityPlugin.unitypackage](/Direct/Unity/KidozUnityPlugin.unitypackage).

## Using the SDK

See full usage example on our [Sample app Main scene script](/Direct/Unity/SampleApp/Assets/Scenes/MainCode.cs)
1. Select your relevant script file.
2. Add ```using KidozSDK;``` in the using section of your code.

#### SDK initialization
Set the init callback event handlers, then initialize the SDK with your publisher ID and security token:
```csharp
Kidoz.initSuccess += < onSDKInit >;
Kidoz.initError += < onSDKInitFailed >;
Kidoz.init("<publisher id>", "<security token>");
```

#### Interstitial lifecycle methods callbacks:

Invoke the following method to load an interstitial ad.
```csharp
Kidoz.loadInterstitialAd();
```
Invoke the following method to show the ad after onInterstitialLoaded callback is triggered.
```csharp
Kidoz.showInterstitial();
```
Before loading the first interstitial ad set following callback event handlers:
```csharp
Kidoz.onInterstitialLoaded += < onInterstitialLoaded >;
Kidoz.onInterstitialFailedToLoad += < onInterstitialFailedToLoad >;
Kidoz.onInterstitialShown += < onInterstitialShown >;
Kidoz.onInterstitialFailedToShow += < onInterstitialFailedToShow >;
Kidoz.onInterstitialImpression += < onInterstitialImpression >;
Kidoz.onInterstitialClosed += < onInterstitialClosed >;
```
#### Rewarded lifecycle methods callbacks:

Invoke the following method to load a rewarded ad.
```csharp
Kidoz.loadRewardedAd();
```
Invoke the following method to show the ad after onRewardedLoaded callback is triggered.
```csharp
Kidoz.showRewarded();
```
Before loading the first rewarded ad set following callback event handlers:
```csharp
Kidoz.onRewardedLoaded += < onRewardedLoaded >;
Kidoz.onRewardedFailedToLoad += < onRewardedFailedToLoad >;
Kidoz.onRewardedShown += < onRewardedShown >;
Kidoz.onRewardedFailedToShow += < onRewardedFailedToShow >;
Kidoz.onRewardedImpression += < onRewardedImpression >;
Kidoz.onRewardedReceived += < onRewardedReceived >;
Kidoz.onRewardedClosed += < onRewardedClosed >;
```

### Banner lifecycle methods callbacks:

Invoke the following method to load and show a banner ad.
```csharp
// Set the flag isAutoShow to false if you don't want to automatically show the banner once loaded.
// Set the requested banner position: BOTTOM_CENTER, TOP_CENTER, TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT.
Kidoz.loadBanner(true, Kidoz.BANNER_POSITION.BOTTOM_CENTER);
```
In case you choose to set the isAutoShow to false, invoke the following method to show the banner after onBannerLoaded callback is triggered.
```csharp
Kidoz.showBanner();
```
Hide the banner or move it with:
```csharp
Kidoz.hideBanner();
Kidoz.setBannerPosition(Kidoz.BANNER_POSITION.TOP_CENTER);
```
Before loading the first banner ad set following callback event handlers:
```csharp
Kidoz.onBannerLoaded += < onBannerLoaded >;
Kidoz.onBannerFailedToLoad += < onBannerFailedToLoad >;
Kidoz.onBannerShown += < onBannerShown >;
Kidoz.onBannerFailedToShow += < onBannerFailedToShow >;
Kidoz.onBannerImpression += < onBannerImpression >;
Kidoz.onBannerClosed += < onBannerClosed >;
```
Every callback receives a `string` argument.

### Other methods
```csharp
Kidoz.isInitialised();            // true once the SDK finished initializing
Kidoz.getIsInterstitialLoaded();  // true when an interstitial is ready to show
Kidoz.getIsRewardedLoaded();      // true when a rewarded ad is ready to show
Kidoz.getSdkVersion();            // native Kidoz SDK version
Kidoz.getPlayerVersion();         // ad player version
Kidoz.getPluginVersion();         // Unity plugin version
```

## iOS integration

**iOS SKAdNetwork Support**

Please make sure to include the Kidoz ad network ID in your app property list file (Info.plist):

```java
v79kvwwj4g.skadnetwork	
```
	
For more information, see [Configuring ad network IDs on Unity](https://docs.unity.com/ads/ConfiguringAdNetworkIDs.html) and  [Configuring a Source App for SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).

**Build tips**

If you encounter issues while building your iOS application you may try the following:

On <b>project level</b> build settings and not on target add:

1. Library Search Path:
```java   
$(SDKROOT)/usr/lib/swift $(TOOLCHAIN_DIR)/usr/lib/swift-5.5/$(PLATFORM_NAME) $(TOOLCHAIN_DIR)/usr/lib/swift/$(PLATFORM_NAME)
```
See https://stackoverflow.com/a/65602500/5572423


2. Runpath Search Path:
```java
/usr/lib/swift $(inherited) @executable_path/Frameworks
```
See https://stackoverflow.com/a/57669947/5572423

**Kidoz iOS Interstitial best practices**
- The preferred timing to show Interstitial Ads: Before the game ends, between game levels, after completing a game level.   
- Some Interstitial Ads may contain video with sound. In order to maximize the user experience, it is important to mute or pause game background sounds and pause the game while the Interstitial is displayed. This can be achieved by using `onInterstitialShown` and `onInterstitialClosed` callbacks:
```
Kidoz.onInterstitialShown += < onInterstitialShown >;	
Kidoz.onInterstitialClosed += < onInterstitialClosed >;
```
```
private void onInterstitialShown(string  value)  {
// mute/pause background sounds
// pause your game 
}

private void onInterstitialClosed(string  value)  {
// unmute/resume background sounds
// resume your game 
}

OR

Setting the Kidoz.SetiOSAppPauseOnBackground(true); 
```

**Kidoz iOS Rewarded best practices**
- The preferred timing to show Rewarded Ads: Based on the implementation of rewarded logic in your game .   
- Some Rewarded Ads may contain video with sound. In order to maximize the user experience, it is important to mute or pause game background sounds and pause the game flow while the Rewarded is displayed. This can be achieved by using `onRewardedShown` and `onRewardedClosed` callbacks:
```
Kidoz.onRewardedShown += onRewardedShown;  
Kidoz.onRewardedClosed += onRewardedClosed;
```
```

private void onRewardedShown(string value) {
//mute/pause background sounds
//pause your game 
}

private void onRewardedClosed(string value) {
//unmute/resume background sounds
//resume your game 
}

OR

Setting the Kidoz.SetiOSAppPauseOnBackground(true); 
```
