Account represents enrolled identity of a user. Every successful [[activation|(De)Activation]] will create a new account in CM SDK. Data associated with each account are stored in internal storage of CM SDK.

### AccountsManager

Application should use `AccountsManager` class to get an instance of an account. It has several methods for retrieving 
accounts.

_Android:_ 
```java
try {
    val accounts: Array<CMAccount> = CMAccountsManager.instance(context).getAll()
    val account: CMAccount = accounts[0]
} catch (e: CMStorageException) {
    // handle failure
}
```
_iOS - Swift:_ 
```swift
let accounts = AccountsManager().all()
if let account = accounts.first() {
    // use account instance
}

// or

let codename = // stored account identification value
AccountsManager().account(codename: codename)
```

### Account

By using instance of account, application can communicate with CASE server. Application can use account, for example, to download waiting transactions, generate OTP, update client certificate, get value of various properties, or ping the CASE server. With the few exceptions, every method of account will result in some network communication. As noted in section [Threads](Home#Threads), these methods use listeners resp. completion blocks to pass results to the caller.

Methods of account will invoke various single step processes, that have no state and simply have input and output. Only exception of this rule is `changePin()` method which is explained in next section.

### PinChange

Generally in CASE, PIN is used as default method of user authentication. To change PIN, user has to complete pin change process. It consists of two steps: verification of old PIN and choosing new PIN. These steps have to be called in proper order. After a successful completion of second step, user can use the new pin to authenticate himself.

_Android:_ 
```java
CMAccount account = ...; // get account instance
CMPinChange changePin = account.changePin(context);

byte[] oldPin = ...;//derive value from old user pin
CMPinAuthentication oldPinAuth = new CMPinAuthentication(oldPin)
CMStep1Listener listener = ...;
changePin.step1(oldPinAuth, listener) 

byte[] newPin = ...; // derive value from new user pin       
CMPinAuthentication newPinAuth = new CMPinAuthentication(newPin)
CMStep2Listener listener2 = ...;
changePin.step2(newPinAuth, listener2)
```
_iOS:_ 
```swift
let account: Account = ... // get account instance
let oldPin: Data = ... // derive value from user old pin
account.changePin(oldPin: oldPin) { result in
   result.map { pinChange in
      let newPin: Data = ... // derive value from user new pin
      pinChange.finish(newPin: newPin) { resultNewPin in
         resultNewPin.map {
            // handle successfully changed pin
         }.mapError { error in /*...*/ }
      }
   }.mapError { error in /*...*/ }
}
```

