Gradle configuration
```gradle
implementation 'com.aheaditec.casemobilesdk:cm-sdk-4:8.0.0'
```

In order to work properly, CM SDK has to be initialized by calling init method before calling any other method of CM SDK. It will perform some check and will initialize internal fields for later use.

_Android:_ 
```kotlin
// the SDK provides CMExternalConfigHash implementation of the CMExternalConfig interface
val config: CMExternalConfig = ...
val logProcessor: CMLogProcessor = ...
val talsecCertificates: Map<String, TalsecCertificates> = ...
CMSDKCore.init(context, config, logProcessor, talsecCertificates)
```
_iOS:_ 
```swift
let logger: Loggable = ...
let config: CSMConfigSDK = ...
let talsecCertificates: [String: TalsecCertificates] = ...
CASEmobileSDK.initSDK(with: config, talsecCertificatesForTypes: talsecCertificates, logger: logger)
```

###  Configuration

Some behaviour of CM SDK can by changed by configuration value. There are two types of configuration:

   *  [config from external source](#External_config) (e.g. application, testing code)
   *  [config before build](#Build_config)

### <a name="External_config">External config</a>

Values of this configuration are optionally passed to CM SDK during initialization as instance of Config class. If no config is provided default values of properties will be used.

Supported configuration values are summarized in the following table.

Property's key | Property's description | Property's value data type | Support (default value) Android | Support (default value) iOS | Status
--- | --- | ---|---|---|---
`CMSDK.Config.Crypto.Scheme.Version` | controls used crypto scheme | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | reserved for future use
`CMSDK.Config.Crypto.Flags.UseFingerprintForShortFlags` | controls usage of second bit of threat flags | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active
`CMSDK.Config.Storage.Version` | controls version of internal storages collection | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | reserved for future use
`CMSDK.Config.Network.Timeout.Request` | controls network timeout for connection | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (10) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (20) | active
`CMSDK.Config.Network.Timeout.Response` | controls network timeout for  communication | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (0) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (120) | active
`CMSDK.Config.Network.ServerIsMock` | controls behavior used to communicate with mock server | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active

### <a name="Build_config">Build config</a>

Values of this configuration are hard-coded into the library during the build process. It contains:

Property's key | Property's description | Property's value data type | Support (default value) Android | Support (default value) iOS | Status
--- | --- | ---|---|---|---
USE_NATIVE_PBKDF2 | controls usage of native derivation function | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (true) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/notOK.png) (-) | active
LOG_CRYPTO_DATA | controls logging of debug crypto values	 | boolean | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (false) | active
KDF_MODE | controls reaction to positive root check		 | integer | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/OK.png) (1) | ![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/notOK.png) (-) | active

