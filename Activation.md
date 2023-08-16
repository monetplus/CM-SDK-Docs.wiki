Enrollment process of pairing identity of user with integrating application is called activation in CM SDK. During this process, data needed for [[account instance|Accounts]] are created (or received) and stored to storage.

Process of activation consists of multiple steps. At least 3 steps are required to perform an activation, but it can contain more optional steps.

Usually, identity of an user is verified using an activation code, that is delivered by some independent channel and can have multiple parts. Additional verification steps of user's device or credentials may be applied. Also, in the activation process, user should enter his PIN, that will be used as knowledge factor for authentication later in activated application.

### <a name="ActivationActivation">Activation</a>

Class that is responsible for activation process is called `Activation`. It has method for both mandatory and optional activation steps. All steps have to be performed in proper order and on the same instance of the class. Mandatory steps are changing the state of an instance, optional steps do not have to.

Mandatory steps are:

* initiate - initializes session
* confirm - verifies last part of activation code
* finish - checks if all generated data are correct and stores them

Optional steps are (can be used between init and finish):
* verifyPin - perform user authentication (usable only if user already has PIN)
* verifyPassword - perform user authentication (with a password from external system)
* verifyActivationCode - verifies part of activation code
* requestSmsCode - requests sending of SMS with one-time code to user's phone
* getVerificationSmsText - requests text that will be sent as SMS from user's phone to backend 
* requestActivationTransaction - creates transaction that will be authorized by user's another CASE mobile instance 
* verifyPasswordWithActivationCode - verifies two factors simultaneously - external password and activation code 
* verifyPinWithActivationCode - verifies two factors simultaneously - pin and activation code)
* cancelActivation - cancels activation process
* canProceedWithActivation - check if activation can continue if it was waiting for something
* establishDeviceSigningKey - generates & attest additional keypair for special form of signature

_Android:_
```java
CMAccountType type = ...; // get account type instance
CMActivation act = CMActivation.instance(context);
```
```java
String nickname = ...; // get nickname from user
CMInitListener listener = ...;
act.init(nickname, type, null, listener);
```
```java
byte[] pin = ...; // derive value from user pin
CMPinAuthentication pinAuthentication = CMPinAuthentication.instanceForPin(pin);
CMUpdateListener listener = ...;
act.verifyPin(pinAuthentication, listener);
```
```java
byte[] password = ...; // derive value from user password
CMPasswordAuthentication pwdAuthentication = CMPasswordAuthentication.instanceForPassword(password);
CMUpdateListener listener = ...;
act.verifyPassword(pwdAuthentication, listener);
```
```java
CMRequestSmsCodeListener listener = ...;
act.requestSmsCode(listener);
```
```java
CMVerificationSmsListener listener = ...;
act.getVerificationSmsText(listener)
```
```java
CMUpdateListener listener = ...;
act.canProceedWithActivation(listener)
```
```java
CMUpdateListener listener = ...;
act.requestActivationTransaction(listener)
```
```java
String activationCode = ...; // get activation code from user
CMVerifyACListener listener = ...;
act.verifyActivationCode(activationCode, CMConstants.ACTIVATION_CODE_TYPE_AC_CC, listener);
```
```java
String activationCode = ...; // get activation code from user
byte[] password = ...; // derive value from user password
CMPasswordAuthentication pwdAuthentication = CMPasswordAuthentication.instanceForPassword(password);
CMVerifyPasswordWithActivationCodeListener listener = ...;
act.verifyPasswordWithActivationCode(pwdAuthentication, activationCode, CMConstants.ACTIVATION_CODE_TYPE_AC_CC, listener);
```
```java
String activationCode = ...; // get activation code from user
byte[] pin = ...; // derive value from user pin
CMPinAuthentication pinAuthentication = CMPinAuthentication.instanceForPin(pin);
CMVerifyPinWithActivationCodeListener listener = ...;
act.verifyPinWithActivationCode(pinAuthentication, activationCode, CMConstants.ACTIVATION_CODE_TYPE_AC_CC, listener);
```
```java
CMCancelActivationListener listener = ...;
act.cancelActivation(listener)
```
```java
String activationCode = ...; // get activation code from user
CMConfirmListener listener = ...;
act.confirm(null, activationCode,  CMConstants.ACTIVATION_CODE_TYPE_OTP, EnumSet.of(AuthenticationMethod.PIN, AuthenticationMethod.FINGERPRINT), listener);
```
```java
CMFinishListener listener = ...;
act.finish(cmPinAuthentication, listener);
```
_iOS:_ 
```swift
let accountType = ... // see AccountTypes
let act = Activation.instance()
 
let nickname: String = ... // get nickname from user
act.initiateActivation(nickname: nickname, accountType: accountType, clientCertificateConfiguration: nil) { (result) in /*...*/ }
```
```swift
let clientId: String = ... // define value for app
let appAttestationId: String = ... // define value for app
act.establishDeviceSigningKey(clientId: clientId, appAttestationId: appAttestationId) { (result) in /*...*/ }
```
```swift
let pin: Data = ... // derive value from user pin
act.verifyPin(pin: pin) { (result) in /*...*/ }
```
```swift
let password: String = ... // derive value from user password
act.verifyPassword(password: password) { (result) in /*...*/ }
```
```swift
let activationCode: String = ... // get activation code from user
act.verifyActivationCode(activationCode: activationCode, activationCodeType: ActivationCodeType.acCc) { (result) in /*...*/ }
```
```swift
let password: String = ... // derive value from user password
let activationCode: String = ... // get activation code from user
act.verifyPasswordWithActivationCode(password: password, activationCode: activationCode, activationCodeType: ActivationCodeType.acCc) { (result) in /*...*/ }
```
```swift
let pin: Data = ... // derive value from user pin
let activationCode: String = ... // get activation code from user
act.verifyPinWithActivationCode(pin: pin, activationCode: activationCode, activationCodeType: ActivationCodeType.acCc) { (result) in /*...*/ }
```
```swift
act.requestSmsCode(/*sendOverVoice: true*/) { (result) in /*...*/ }
```
```swift
act.getVerificationSmsText { (result) in /*...*/ }
```
```swift
act.canProceedWithActivation { (result) in /*...*/ }
```
```swift
act.requestActivationTransaction { (result) in /*...*/ }
```
```swift
let requestedAuthenticationMethods: [AuthenticationMethod] = [.pin]
act.confirm(appId: nil, activationCode: activationCode, activationCodeType: ActivationCodeType.acCc, requestedAuthenticationMethods: requestedAuthenticationMethods) { (result) in /*...*/ }
```
```swift
let pin: Data = ... // derive value from user pin
act.finish(pin: pin) { (result) in /*...*/ }
```

### AppData
In few cases, there is an `appData` parameter in method or in callback method. It is used to transfer data - not related to activation of an account, but required by application - from server to application.
