This part help you to add VMFiveAds to `Mopub Mediation`.

# Prepare
* Installed `VMFiveAdNetwork` from `CocoaPod` / `Manual`.
* Installed `mopub-ios-sdk` from `CocoaPod` / `Manual`.
* Downloaded the latest release zip file from [releases](https://github.com/VMFive/ios-sdk/releases), download `3.1.1.zip` in this sample.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-03-15+%E4%B8%8A%E5%8D%8811.25.34.png)

* Unzip `3.1.1.zip`, we will see files like below.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-03-15+%E4%B8%8A%E5%8D%8811.31.49.png)

## Setup in your App
* Drag `VMFiveMoPubAdapter` folder into your project.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-03-15+%E4%B8%8A%E5%8D%8811.37.09.png)

* We need to let `mopub-ios-sdk` know `VMFiveAdNetwork` in our project first. Search `MOPUBNativeVideoAdRenderer.m` using `Xcode`.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-03-15+%E4%B8%8A%E5%8D%8811.42.45.png)

* Click `MOPUBNativeVideoAdRenderer.m` and find a method named `rendererConfigurationWithRendererSettings:`.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-03-15+%E4%B8%8A%E5%8D%8811.46.09.png)

* There is a single item `MOPUBNativeVideoCustomEvent` in the array `config.supportedCustomEvents`. We add `VMFiveNativeVideoCustomEvent` like below.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-03-15+%E4%B8%8A%E5%8D%8811.49.51.png)

# Troubleshooting

## SDK Not Found in Swift Project
Add `Objective-C Bridging Header` in `Build Setting`.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-04-13+%E4%B8%8B%E5%8D%881.59.18.png)

There is a [Bridging.h](https://github.com/VMFive/ios-sdk-demo-swift/blob/feature/fix_for_swift3/ios-sdk-demo-swift/Bridging.h) sample file.

## @import mopub_ios_sdk; Error in Swift Project
Different version `Mopub SDK` maybe have the different framework name. The old version named `mopub_ios_sdk`, and `MoPub` for the new version. We can check the current name in `Pods/Products`.

![](https://s3-ap-northeast-1.amazonaws.com/daidoujiminecraft/Daidouji/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2017-04-13+%E4%B8%8B%E5%8D%882.06.57.png)

# Mopub Website Setting

* Set `VMFiveNativeVideoCustomEvent` in `CUSTOM EVENT CLASS`
* Set `{ "testMode": 1, "placement": "yourplacement", "apiKey":"yourapikey" }` in `CUSTOM EVENT CLASS DATA`

```javascript
{ 
	"testMode": 1, 
	"placement": "yourplacement", 
	"apiKey": "yourapikey" 
}
```
Please make sure `testMode` is `0` before you publish your app

# Example
[Objective-C](https://github.com/VMFive/ios-sdk-demo/tree/master/ios-sdk-demo/ViewControllers/MoPubNativeAdSample) / [Swift](https://github.com/VMFive/ios-sdk-demo-swift/tree/feature/fix_for_swift3/ios-sdk-demo-swift/ViewControllers/MoPubNativeAdSample)