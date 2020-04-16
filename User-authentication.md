CM SDK supports multiple means for user authentication. Application can use any of them, if it is supported by particular process or transaction. Currently, there are 3 types of user authentication:

* [PIN](#User_authenticationPin) - authentication with PIN (or password)
* [Confirm](#User_authenticationConfirmation) - confirmation without user credentials
* [Biometrics](#User_authenticationBiometrics) - authentication with user biometrics

In CM SDK different kinds of authentication are abstracted by Authentication interface (resp. protocol). Methods that require a user authentication will need an instance of any Authentication subclass as one of the input parameters. If method requires specific type of user authentication, parameter is of the corresponding type.

_Android:_
```java
interface CMAuthentication ...
class CMPinAuthentication implements CMAuthentication ...
class CMConfirmAuthentication implements CMAuthentication ...
class CMBiometricAuthentication implements CMAuthentication ...
```
_iOS (swift):_ 
```swift
protocol CSMAuthentication: NSObjectProtocol ...
class CSMPinAuthentication: NSObject, CSMAuthentication ...
class CSMConfirmAuthentication: NSObject, CSMAuthentication ...
class CSMBiometricAuthentication: NSObject, CSMAuthentication ...
```

### <a name="User_authenticationPin">Authentication with PIN</a>

Most basic user authentication in CM SDK is authentication with PIN, or generally, any form of password.

PinAuthentication class is simple wrapper of pin data. From plain value of user's PIN, application should derive some binary data. Anything from simple UTF-8 encoding to more complex derivation like hashing or PBKDF2 is acceptable. These data can be used to create an instance of PinAuthentication class and use as an input to CM SDK methods.

_Android:_
```java
byte[] pinData = = ...;//derive value from user pin
CMAuthentication userAuth = CMPinAuthentication.instanceForPin(pinData);
//or
CMAuthentication userAuth = new CMPinAuthentication(pinData);
```
_iOS:_ 
```swift
let pinData: Data = ...//derive value from user pin
let userAuth: CSMAuthentication = CSMPinAuthentication.instance(forPin: pinData)
//or
let userAuth: CSMAuthentication = CSMPinAuthentication(pin: pinData)
```

### <a name="User_authenticationConfirmation">Authentication by confirmation</a>

Confirmation is not really an authentication. It represents user confirmation without authenticating himself. Security of this kind of authentication is weak, therefore, it is disabled by default. For better user experience, it can be enabled for some types of transactions.

To create ConfirmAuthentication instance no input from application is required.

_Android:_
```java
CMAuthentication userAuth = CMConfirmAuthentication.instance;
//or
CMAuthentication userAuth = new CMConfirmAuthentication();
```
_iOS:_ 
```swift
let userAuth: CSMAuthentication = CSMConfirmAuthentication.instance
//or
let userAuth: CSMAuthentication = CSMConfirmAuthentication()
```

### <a name="User_authenticationBiometrics">Authentication with biometrics</a>

The latest version of operating systems support also biometric authentication. CM SDK requires at least one of user's fingerprints to be enrolled in the device. Applications can authenticate user using enrolled fingers.

CASE is using biometric authentication as one of alternative authentications. Each alternative authentication method has a separate shared secret with CASE server and can be activated only after successful verification of PIN.

In CM SDK, biometrics authentication consists of a few related scenarios. Application can [check](#checkBiometrics) if device supports biometric authentication, [activate](#activateBiometrics) or [deactivate](#deactivateBiometrics) biometrics authentication for particular account and create BiometricsAuthentication instance for methods that consume it.

#### <a name="checkBiometrics">Check biometrics support</a>

To check if biometrics can be used on a particular device, following methods can be used.

On Android:
```
new FingerprintPropertiesImpl().canUseFingeprints(context);
```
It checks:
* Android 6.0+ (SDK_INT >= M)
*  hardware available ([isHardwareDetected()](https://developer.android.com/reference/android/hardware/fingerprint/FingerprintManager.html#isHardwareDetected()))
*  enrolled fingerprints ([hasEnrolledFingerprints()](https://developer.android.com/reference/android/hardware/fingerprint/FingerprintManager.html#hasEnrolledFingerprints()))

On iOS:
```swift
Utils.hasBiometryEnrolled().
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
```java
//1.
EnumSet<CMAuthenticationMethod> requestedAuthMethods = EnumSet.of(..., CMAuthenticationMethod.Biometrics);
CMActivation.instance(context).confirm(..., requestedAuthMethods ...);
 
//or
 
//2.
CMPinAuthentication userAuth = ...;
CMAccount account = ...;
account.activateBiometricAuthentication(context, userAuth, listener);
```
_iOS:_ 
```swift
//1.
let requestedAuthenticationMethods: [CSMAuthenticationMethod] = [..., .biometrics]
CSMActivation.activationInstance.confirm(..., requestedAuthenticationMethods: requestedAuthMethods, ...)

//or
 
//2.
let pinAuth: CSMPinAuthentication = ...
let account: CSMAccount = ...
account.activateBiometricAuthentication(pinAuth: pinAuth, newMethod: .biometrics, completionHandler: completion)
```

#### <a name="deactivateBiometrics">Deactivation for account</a>

Deactivation will remove data related to biometric authentication from internal storage.

_Android:_
```java
CMAccount account = ...;
account.deactivateBiometricAuthentication();
```
_iOS:_ 
```swift
let account: CSMAccount  = ...
account.deactivateBiometricAuthentication()
```

#### Create instance

Usage of BiometricsAuthentication consists of few steps:

1. Check if account has activated biometric authentication
2. Create an instance of BiometricsAuthentication
3. use instance to authenticate user (Android only), see google's documentation of particular api
4. pass instance to CM SDK method

_Android:_
```java
CMAccount account = ...;
// 1.
boolean activated = account.isFingeprintAuthenticationActivated(context); 
// 2.
CMBiometricAuthentication bioAuth = account.getBiometricAuthentication(context);
 
// 3.
BiometricPrompt biometricPrompt = ...
BiometricPrompt.PromptInfo promptInfo = ...
BiometricPrompt.CryptoObject cryptoObject = bioAuth.getCryptoObjectForCompatBiometricPrompt(); 
biometricPrompt.authenticate(promptInfo, cryptoObject);
 
// 4.
CMTransaction trx = ...;
trx.authorize(..., bioAuth, ...);
```
_iOS:_ 
```swift
let account: CSMAccount  = ...
// 1.
BOOL activated = account.isBiometricAuthenticationActivated()
 
// 2.
let prompt: String = ...
let bioAuth = account.getBiometricAuthentication(prompt: prompt)
 
// 4.
let trx: CSMTransaction = ...
trx.authorize(..., authentication: bioAuth, ...)
```
