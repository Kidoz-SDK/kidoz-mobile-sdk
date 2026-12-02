# Unity ironSource Adapter

On iOS the Kidoz ironSource Adapter needs LevelPlay Unity Plugin 9.7.0 or later, see [iOS: Swift Package Manager](#ios-swift-package-manager).<BR>

Check out the [ironSource Integration Documentation](https://developers.is.com/ironsource-mobile/unity/unity-plugin/) for app level integration.

## Integration Steps:

Download and import [KidozIronSourceAdapter.unitypackage](/Mediation/IronSource%20LevelPlay%20Adapter/Unity/KidozIronSourceAdapter.unitypackage) into your Project's Asset Folder.
	
## iOS: Swift Package Manager

On iOS the Kidoz SDK and the Kidoz ironSource Adapter are Swift packages, so the LevelPlay SDK has to come as one too:
- LevelPlay Unity Plugin 9.7.0 or later, which declares the LevelPlay SDK as a Swift package.
- External Dependency Manager for Unity (EDM4U) 1.2.189 or later, with its Swift Package Manager setting on (the default). See [Getting Started](/Direct/Unity#getting-started) of the Kidoz Unity Plugin.

With an older LevelPlay Unity Plugin, which declares the LevelPlay SDK as a CocoaPod, update it. If you can't, turn EDM4U's Swift Package Manager setting off and stay on the last Kidoz packages on CocoaPods: the [Kidoz Unity Plugin 11.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Direct/Unity/KidozUnityPlugin.unitypackage) and the [Kidoz ironSource Adapter 3.0.0](https://github.com/Kidoz-SDK/kidoz-mobile-sdk/blob/4664f4573cf3363d4678afe49af4a93eb5c593e1/Mediation/IronSource%20LevelPlay%20Adapter/Unity/KidozIronSourceAdapter.unitypackage).

## iOS integration

Please make sure to include the Kidoz ad network ID in your app property list file (Info.plist):

```java
v79kvwwj4g.skadnetwork	
```
For more information, see [Configuring a Source App for SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).
