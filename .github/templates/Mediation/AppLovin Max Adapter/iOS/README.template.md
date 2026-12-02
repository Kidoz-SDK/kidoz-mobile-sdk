# Kidoz Applovin Adapters

## Requirements
- iOS 14.0 or higher
- Xcode 26.2 or higher
- Kidoz iOS SDK 11.x
- AppLovin MAX SDK 13.6.0 or higher

Check out the [Max Mediation Documentation](https://dash.applovin.com/documentation/mediation/ios/getting-started/integration) for app level integration.

## Integration Steps:

Add the adapter with Swift Package Manager: open **File > Add Package Dependencies…** in Xcode, enter the package URL below, set the dependency rule to **Exact Version** `{{VERSION}}`, and add the `KidozApplovinAdapter` product to your app target:
```
https://github.com/Kidoz-SDK/kidoz-applovin-adapter-swift-package
```

The last Kidoz Applovin Adapter version on CocoaPods is 3.0.0; move to Swift Package Manager to get later versions.

## iOS SKAdNetwork Support

Please make sure to include the Kidoz ad network ID in your app property list file (Info.plist):

```java
v79kvwwj4g.skadnetwork	
```
For more information, see [Configuring a Source App for SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app).
