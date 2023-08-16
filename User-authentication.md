CM SDK supports multiple means for user authentication. Application can use any of them, if it is supported by particular process or transaction. Currently, there are 3 types of user authentication:

* [PIN](#User_authenticationPin) - authentication with PIN (or password)
* [Confirm](#User_authenticationConfirmation) - confirmation without user credentials
* [Biometrics](#User_authenticationBiometrics) - authentication with user biometrics

In CM SDK different kinds of authentication are abstracted by Authentication interface/enum. Methods that require a user authentication will need an instance of any Authentication subclass / item of Authentication enum as one of the input parameters.

_Android:_
If method requires specific type of user authentication, parameter is of the corresponding type.
```kotlin
interface CMAuthentication ...
class CMPinAuthentication : CMAuthentication ...
class CMConfirmAuthentication : CMAuthentication ...
class CMBiometricAuthentication : CMAuthentication ...
```
_iOS:_ 
```swift
public enum Authentication {
   case pin(pin: Data)
   case confirm
   case biometrics(prompt: String, biometricType: BiometricType = defaultBiometricType)
}
```

### <a name="User_authenticationPin">Authentication with PIN</a>

Most basic user authentication in CM SDK is authentication with PIN, or generally, any form of password.

`PinAuthentication` class and `Authentication.pin` are simple wrappers of pin data. From plain value of user's PIN, application should derive some binary data. Anything from simple UTF-8 encoding to more complex derivation like hashing or PBKDF2 is acceptable. These data can be used to create an instance of `PinAuthentication` class or `Authentication.pin` enum item and use as an input to CM SDK methods.

_Android:_
```kotlin
val pinData: ByteArray = ... // derive value from user pin
val userAuth: CMAuthentication = CMPinAuthentication.instanceForPin(pinData)
// or
val userAuth: CMAuthentication = CMPinAuthentication(pinData)
```
_iOS:_ 
```swift
let pinData: Data = ...//derive value from user pin
let userAuth = Authentication.pin(pin: pinData)
```

### <a name="User_authenticationConfirmation">Authentication by confirmation</a>

Confirmation is not really an authentication. It represents user confirmation without authenticating himself. Nevertheless, confirmed transaction is still cryptographically signed on device and verified on server. Security of this kind of authentication is weak, therefore, it is disabled by default. For better user experience, it can be enabled for some types of transactions.

_Android:_
To create ConfirmAuthentication instance no input from application is required.
```kotlin
val userAuth: CMAuthentication = CMConfirmAuthentication.instance
//or
val userAuth: CMAuthentication = CMConfirmAuthentication()
```
_iOS:_ 
```swift
let userAuth = Authentication.confirm
```

### <a name="User_authenticationBiometrics">Authentication with biometrics</a>

The latest version of operating systems support also biometric authentication. CM SDK requires at least one of user's fingerprints (or face on iOS) to be enrolled in the device. Applications can authenticate user using enrolled fingers / face.

CASE is using biometric authentication as one of alternative authentications. Each alternative authentication method has a separate shared secret with CASE server and can be activated only after successful verification of PIN.

In CM SDK, biometrics authentication consists of a few related scenarios. Application can [check](#checkBiometrics) if device supports biometric authentication, [activate](#activateBiometrics) or [deactivate](#deactivateBiometrics) biometrics authentication for particular account and create `BiometricsAuthentication` or `Authentication.biometrics` instance for methods that consume it.

#### <a name="checkBiometrics">Check biometrics support</a>

To check if biometrics can be used on a particular device, following methods can be used.

On Android:
```kotlin
FingerprintPropertiesImpl().canUseFingerprints(context)
```
It checks:
* Android 6.0+ (SDK_INT >= M)
*  hardware available ([isHardwareDetected()](https://developer.android.com/reference/android/hardware/fingerprint/FingerprintManager.html#isHardwareDetected()))
*  enrolled fingerprints ([hasEnrolledFingerprints()](https://developer.android.com/reference/android/hardware/fingerprint/FingerprintManager.html#hasEnrolledFingerprints()))

On iOS:
```swift
import CoreUtilities

let deviceBiometrics = DeviceBiometricsFactory.makeDeviceBiometrics()
deviceBiometrics.hasBiometryEnrolled()
```
It checks:
* biometry is available ([canEvaluatePolicy](https://developer.apple.com/documentation/localauthentication/lacontext/1514149-canevaluatepolicy) not returning error code LAError.biometryNotAvailable)
* enrolled fingerprints  ([canEvaluatePolicy](https://developer.apple.com/documentation/localauthentication/lacontext/1514149-canevaluatepolicy) not returning error code LAError.biometryNotEnrolled)

#### <a name="activateBiometrics">Activation for account</a>

There are 2 ways to activate biometric authentication in CM SDK:

1. during account activation
   * in second mandatory step ([confirm]((De)Activation#(De)ActivationConfirm)) application can specify what authentication method should be activated for newly created account
2. additionally, for existing account
   * start single step scenario, that contains verification of PIN after which it will activate biometric authentication

_Android:_
```kotlin
//1.
val requestedAuthMethods = EnumSet.of(..., CMAuthenticationMethod.Biometrics)
CMActivation.instance(context).confirm(..., requestedAuthMethods, ...)
 
//or
 
//2.
val userAuth: CMPinAuthentication = ...
val account: CMAccount = ...
account.activateBiometricAuthentication(context, userAuth, listener)
```
_iOS:_ 
```swift
//1.
let requestedAuthenticationMethods: [AuthenticationMethod] = [..., .face /*or .fingerprint resolved by device hardware i.e. CoreUtilities*/]
Activation.instance().confirm(..., requestedAuthenticationMethods: requestedAuthenticationMethods, ...)

//or
 
//2.
let account: Account = ...
let pinData: Data = ...
let biometricType = BiometricType.face //or .fingerprint resolved by device hardware
account.activateBiometricAuthentication(pin: pinData, biometricType: biometricType, completion: completion)
```

#### <a name="deactivateBiometrics">Deactivation for account</a>

Deactivation will remove data related to biometric authentication from internal storage.

_Android:_
```kotlin
val account: CMAccount = ...
account.deactivateBiometricAuthentication()
```
_iOS:_ 
```swift
let account: Account  = ...
account.deactivateBiometricAuthentication()
```

#### Create instance

Usage of `BiometricsAuthentication` or `Authentication.biometrics` consists of few steps:

1. Check if account has activated biometric authentication
2. Create an instance of `BiometricsAuthentication` or `Authentication.biometrics`
3. use instance to authenticate user (Android only), see google's documentation of particular API
4. pass instance to CM SDK method

_Android:_
```kotlin
val account: CMAccount = ...

// 1.
val activated = account.isFingeprintAuthenticationActivated(context)

// 2.
val bioAuth: CMBiometricAuthentication = account.getBiometricAuthentication(context)

// 3.
val biometricPrompt: BiometricPrompt = ...
val promptInfo: BiometricPrompt.PromptInfo = ...
val cryptoObject: BiometricPrompt.CryptoObject = bioAuth.getCryptoObjectForCompatBiometricPrompt()
biometricPrompt.authenticate(promptInfo, cryptoObject)

// 4.
val trx: CMTransaction = ...
trx.authorize(..., bioAuth, ...)
```
_iOS:_ 
```swift
let account: Account  = ...
// 1.
let activated = account.isBiometricAuthenticationActivated()
 
// 2.
let prompt: String = ...
let bioAuth = Authentication.biometrics(prompt: prompt)
 
// 4.
let transaction: Transaction = ...
transaction.authorize(authentication: bioAuth, completionHandler: completion)
```
