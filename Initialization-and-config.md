In order to work properly, CM SDK has to be initialized by calling init method before calling any other method of CM SDK. It will perform some check and will initialize internal fields for later use.

* Android: `CMSDKCore.init(context);`
* iOS - objC: `[CASEmobileSDK initSDK:nil];`
* iOS - Swift: `CASEmobileSDK.initSDK(nil)`

###  Configuration

Some behaviour of CM SDK can by changed by configuration value. There are two types of configuration:

   *  [config from external source](#External_config) (e.g. application, testing code)
   *  [config before build](#Build_config)

### <a name="External_config">External config</a>

Values of this configuration are optionally passed to CM SDK during initialization as name of properties file that contains configuration values. If no file with configuration is provided:

 * on Android, default values of properties will be used.
 * on iOS, Info.plist file will be used. If some property is not defined, default value will be used.

Currently supported configuration values are summarized in the following table.

Property's key | Property's description | Property's value data type | Support (default value) Android | Support (default value) iOS | Status
--- | --- | ---|---|---|---
`CMSDK.Config.Crypto.Scheme.Version` | controls used crypto scheme | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | reserved for future use
`CMSDK.Config.Crypto.Flags.UseFingerprintForShortFlags` | controls usage of second bit of threat flags | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active
`CMSDK.Config.Storage.Version` | controls version of internal storages collection | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | reserved for future use
`CMSDK.Config.Network.Timeout.Request` | controls network timeout for connection | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (10) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (20) | active
`CMSDK.Config.Network.Timeout.Response` | controls network timeout for  communication | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (120) | active
`CMSDK.Config.Network.ServerIsMock` | controls behavior used to communicate with mock server | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active
`CMSDK.Config.Control.SupportNonTouchIdBiometry` | controls usage of non fingerprint biometry type on apple devices | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/notOK.png) (-) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active
`CMSDK.Config.Storage.UseOldAndroidKeystore` | controls usage of AKS on android from 4.3 to 5.* | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (true) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/notOK.png) (-)

_Android:_ 
```java
// file "cm_config.properties" created in assets
CMSDKCore.init(context, "cm_config.properties"); 
```
_iOS - objC:_ 
```objC
// file "cm_config.plist" added to bundle resources
[CASEmobileSDK initSDK:@"cm_config"];
```
_iOS - Swift:_ 
```swift
// file "cm_config.plist" added to bundle resources
CASEmobileSDK.initSDK("cm_config")
```

### <a name="Build_config">Build config</a>

Values of this configuration are hard-coded into the library during the build process. It contains:

Property's key | Property's description | Property's value data type | Support (default value) Android | Support (default value) iOS | Status
--- | --- | ---|---|---|---
USE_NATIVE_PBKDF2 | controls usage of native derivation function | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (true) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/notOK.png) (-) | active
LOG_NETWORK_CERTS | controls logging of ssl certificates and related info	 | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active
LOG_CRYPTO_DATA | controls logging of debug crypto values	 | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active
SEND_EXCEPTION | controls sending of exceptions to crashlytics	 | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (true) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/notOK.png) (-) | active
KDF_MODE | controls reaction to positive root check		 | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (1) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/notOK.png) (-) | active

