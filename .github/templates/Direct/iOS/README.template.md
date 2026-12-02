# Kidoz iOS Mobile SDK

## Requirements
- iOS 14.0 or higher
- Xcode 26.2 or higher

Kidoz SDK is written in Objective-C and Swift.

## Getting Started

Add the Kidoz SDK with Swift Package Manager: open **File > Add Package Dependencies…** in Xcode, enter the package URL below, set the dependency rule to **Exact Version** `{{VERSION}}`, and add the `KidozSDK` product to your app target:
```
https://github.com/Kidoz-SDK/kidoz-sdk-swift-package
```

The last Kidoz SDK version on CocoaPods is 11.0.0; move to Swift Package Manager to get later versions.

## API Usage and Sample App

See the following API integration documents:

- [Swift](/Direct/iOS/SampleApp/SampleAppSwift) 
- [Objective-C](/Direct/iOS/SampleApp/SampleAppObjc)

### Sample App

The [SampleApp](/Direct/iOS/SampleApp) folder holds a Swift and an Objective-C sample, both built on the shared UI in `CommonSampleApp`. Open `SampleAppSwift/SampleAppSwift.xcodeproj` or `SampleAppObjc/SampleAppObjc.xcodeproj` in Xcode; it fetches the Kidoz SDK through Swift Package Manager.

An app with no Swift code of its own, like the Objective-C sample, needs the Swift libraries on its library search path to link the SDK. The Objective-C sample adds them under **Build Settings > Library Search Paths**:
```
$(TOOLCHAIN_DIR)/usr/lib/swift/$(PLATFORM_NAME)
/usr/lib/swift
```

## Verbose Logging
Verbose logging is off by default. Turn it on while integrating to see detailed SDK logs in the Xcode console, and turn it off before publishing your app.

```Swift
Kidoz.setVerboseLogging(true)
```
```objc
[Kidoz setVerboseLogging:YES];
```

## SKAdNetwork Support

Please make sure to include the Kidoz ad network ID in your app property list file (Info.plist):

```Swift
v79kvwwj4g.skadnetwork	
```

For more information, see [Configuring a Source App for SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_a_source_app). 
