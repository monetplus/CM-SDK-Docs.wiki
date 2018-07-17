CM SDK supports multiple means for user authentication. Application can use any of them, if it is supported by particular process or transaction. Currently, there are 3 types of user authentication:

* [PIN](#User_authenticationPin) - authentication with PIN (or password)
* [Confirm](#User_authenticationConfirmation) - confirmation without user authentication
* [Fingerprint](#User_authenticationFingerprint) - authentication with user fingerprint

In CM SDK different kinds of authentication are abstracted by Authentication interface (resp. protocol). Methods that require an user authentication will need an instance of any Authentication subclass as one of the input parameters. If method requires specific type of user authentication, parameter is of the corresponding type.

_Android:_
```java
interface CMAuthentication ...
class CMPinAuthentication implements CMAuthentication ...
class CMConfirmAuthentication implements CMAuthentication ...
class CMFingerprintAuthentication implements CMAuthentication ...
}
```
_iOS (swift):_ 
```swift
protocol CSMAuthentication: NSObjectProtocol ...
class CSMPinAuthentication: NSObject, CSMAuthentication ...
class CSMConfirmAuthentication: NSObject, CSMAuthentication ...
class CSMFingerprintAuthentication: NSObject, CSMAuthentication ...
```

### <a name="User_authenticationPin">Authentication with PIN</a>


Most basic user authentication in CM SDK is authentication with PIN, or generally, any form of password.

PinAuthentication class is simple wrapper of pin data. From plain value of user's PIN, application should derive some data. These data can be used to create an instance of PinAuthentication class and use as an input to CM SDK methods.

_Android:_
```java
byte[] pinData = = ...;//derive value from user pin
CMAuthentication userAuth = CMPinAuthentication.instanceForPin(pinData);
//or
CMAuthentication userAuth = new CMPinAuthentication(pinData);
```
_iOS - objC:_ 
```objC
NSData *pinData = ...;//derive value from user pin
id<CSMAuthentication> userAuth = [[CSMPinAuthentication alloc] initWithPin:pinData];
//or
id<CSMAuthentication> userAuth = [CSMPinAuthentication instanceForPin:pinData];
```
_iOS - Swift:_ 
```swift
let pinData: Data = ...//derive value from user pin
let userAuth: CSMAuthentication = CSMPinAuthentication.instance(forPin: pinData)
//or
let userAuth: CSMAuthentication = CSMPinAuthentication(pin: pinData)
```

### <a name="User_authenticationConfirmation">Authentication by confirmation</a>

Confirmation is not really an authentication. It represents user confirmation without authenticating himself. Security of this kind of authentication is weak, therefore, it is disabled by default. For better user experience, it can be enabled for some types of transactions.

To create ConfirmAuthentication instance no data from application are required.

_Android:_
```java
CMAuthentication userAuth = CMConfirmAuthentication.instance;
//or
CMAuthentication userAuth = new CMConfirmAuthentication();
```
_iOS - objC:_ 
```objC
id<CSMAuthentication> userAuth = [[CSMConfirmAuthentication alloc] init];
//or
id<CSMAuthentication> userAuth = [CSMConfirmAuthentication instance];
```
_iOS - Swift:_ 
```swift
let userAuth: CSMAuthentication = CSMConfirmAuthentication.instance
//or
let userAuth: CSMAuthentication = CSMConfirmAuthentication()
```

### <a name="User_authenticationFingerprint">Authentication with fingerprint</a>

Latest version of operating systems support also fingerprint authentication. At least one of user's fingerprints has to be enrolled in the device. Applications can authenticate user using enrolled fingers.

CASE is using fingerprint authentication as one of alternative authentications. Each alternative authentication has a separate shared secret with server and can be activated only after successful proof of knowing PIN.

In CM SDK fingerprint authentication consists of a few related scenarios. Application can [check](#checkFingerprint) if device supports fingerprint authentication, [activate](#activateFingerprint) or [deactivate](#deactivateFingerprint) fingerprint authentication for particular account and create FingerprintAuthentication instance for methods that require it.

#### <a name="checkFingerprint">Check fingerprint support</a>

To check if fingerprints can be used on particular device FingerprintAuthentication has static method.

On Android it checks:

* Android 6.0+ (SDK_INT >= M)
*  hardware available ([isHardwareDetected()](https://developer.android.com/reference/android/hardware/fingerprint/FingerprintManager.html#isHardwareDetected()))
*  enrolled fingerprints ([isHardwareDetected()](https://developer.android.com/reference/android/hardware/fingerprint/FingerprintManager.html#hasEnrolledFingerprints()))
```
CMFingerprintUserAuth.canUseFingeprints(context);
```

On iOS it checks:

* iOS 9.0+ (`@available(iOS 9, *)`)
* biomerty is available ([canEvaluatePolicy](https://developer.apple.com/documentation/localauthentication/lacontext/1514149-canevaluatepolicy) not returning error code LAErrorBiometryNotAvailable)
* Touch ID sensor abailable (no Face ID) ([LAContext.biometryType](https://developer.apple.com/documentation/localauthentication/lacontext/2867583-biometrytype) == LABiometryTypeTouchID)
  * to enable Face ID, application can provide [configuration value](Initialization%20and%20config#External_config) to CM SDK
* enrolled fingerprints  ([canEvaluatePolicy](https://developer.apple.com/documentation/localauthentication/lacontext/1514149-canevaluatepolicy) not returning error code LAErrorBiometryNotEnrolled)
```
[CSMFingerprintUserAuth canUseFingeprints];
```

#### <a name="activateFingerprint">Activation for account</a>

There are 2 ways to activate fingerprint authentication in CM SDK:

1. during account activation
   * in second mandatory step ([confirm]((De)Activation#(De)ActivationConfirm)) application can specify what authentication method should be activated for newly created account
2. additionaly, for existing account
   * start one step scenario, that contains verification of PIN, to activate fingerprint authentication

_Android - activation:_
```java
//1.
EnumSet<CMAuthenticationMethod> requestedAuthMethods = EnumSet.of(CMAuthenticationMethod.Pin, CMAuthenticationMethod.Fingerprint);
CMActivation.instance(context).confirm(... requestedAuthMethods ...);
 
//or
 
//2.
CMPinAuthentication userAuth = ...;
CMAccount account = ...;
account.activateFingeprintAuthentication(context, userAuth, listener);
```
_iOS - activation:_ 
```objC
//1.
CSMAuthenticationMethod requestedAuthMethods = CSMAuthenticationMethodPin | CSMAuthenticationMethodFingerprint;
[[CSMActivation instance] confirmWith ... requestedAuthMethods:requestedAuthMethods ...];
 
//or
 
//2.
CSMPinAuthentication *pinAuth = ...;
CSMAccount *account = ...;
[account activateFingerprintAuthenticationWithPin:pinAuth completionHandler: completion];
```

#### <a name="deactivateFingerprint">Deactivation for account</a>

Deactivation will remove data related to fingerprint authentication from internal storages.

_Android - deactivation:_
```java
CMAccount account = ...;
account.deactivateFingeprintAuthentication();
```
_iOS - deactivation:_ 
```objC
CSMAccount *account = ...;
[account deactivateFingerprintAuthentication];
```

#### Create instance

Usage of FingeprintAuthentication consists of few steps:

1. Check if account has activated fingerprint authentication
2. Create instance
3. use instance to authenticate user (Android only)
4. pass instance to CM SDK method

_Android - authentication:_
```java
CMAccount account = ...;
// 1.
boolean activated = account.isFingeprintAuthenticationActivated(context); 
// 2.
CMFingerprintAuthentication fpAuth = account.getFingerprintAuthentication(context);
// or
CMFingerprintAuthentication fpAuth = CMFingerprintAuthentication.newInstanceForAccount(account);
 
// 3.
CryptoObject cryptoObj = fpAuth.getCryptoObject();
FingerprintUiHelper helper = ...; //from google fingerprint sample
helper.startListening(cryptoObj);
 
// 4.
CMTransaction trx = ...;
trx.authorize(... fpAuth ...);
```
_iOS - authentication:_ 
```objC
CSMAccount *account = ...;
// 1.
BOOL activated = [account isFingeprintAuthenticationActivated];
 
// 2.
NSString *prompt = ...; // prompt for system dialog
CSMFingerprintAuthentication *fpAuth = [account getFingerprintAuthenticationWithPrompt:prompt]
// or
CSMFingerprintAuthentication *fpAuth = [[CSMFingerprintAuthentication alloc] initWithPrompt:@"prompt for testing"];
 
// 4.
CSMTransaction *trx = ...;
[trx authorize ... authentication:fpAuth ...];
```
