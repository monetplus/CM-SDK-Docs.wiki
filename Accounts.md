## Accounts

Account represents enrolled identity of a user. Every successful [[activation|(De)Activation]] will create a new account in CM SDK. Data associated with each account are stored in internal storage of CM SDK.

### AccountsManager

Application should use `AccountsManager` class to get an instance of an account. It has several methods for retrieving 
accounts.

* Android: 
```java
try {
    CMAccount[] accounts = CMAccountsManager.instance(context).getAll();
    CMAccount account = accounts[0]
} catch (CMStorageException e) {
    //handle failure
}
```
* iOS - objC: 
```objC
NSSet<CSMAccount*>* accounts = [[CSMAccountsManager instance] allAccounts];
CSMAccount* account = [accounts anyObject];
```
* iOS - Swift: 
```swift
let accounts = CSMAccountsManager.instance().allAccounts()
if let account = accounts.first() {
    ...
}
```

### Account

By using instance of account, application can communicate with CASE server. Application can use account, for example, to download waiting transactions, generate OTP, update client certificate, get value of various properties, or ping the CASE server. With the few exceptions, every method of account will result in some network communication. As noted in section [Threads](Home#Threads), these method use listeners resp. completion blocks  to pass results to caller.

Methods of account will invoke various single step processes, that have no state and simply have input and output. Only exception of this rule is `changePin()` method which will be explained in next section.

### PinChange

Generally in CASE, PIN is used as default method of user authentication. To change PIN, user have to complete pin change process. It consist of two steps: verification of old PIN and choosing new PIN. PinChange class have methods for both of them. These steps have to be called in proper order. After a successful completion of second step, user can use new pin to authenticate himself.

* Android: 
```java
CMAccount account = ...;//get account instance
CMPinChange changePin = account.changePin(context);
byte[] oldPin = ...;//derive value from old user pin
CMPinAuthentication userAuthOld = CMPinAuthentication.instanceForPin(oldPin))
changePin.step1(userAuthOld, new CMListeners.PinChange.CMStep1Listener() {
 
    @Override
    public void onStep1Success() {
        byte[] newPin = ...;//derive value from new user pin       
        CMPinAuthentication userAuthNew = CMPinAuthentication.instanceForPin(newPin))
        changePin.step2(userAuthNew, new CMListeners.PinChange.CMStep2Listener() {
            @Override
            public void onStep2Success() {
                //success
            }
 
            @Override
            public void onStep2Failure(CMException e) {
                //handle error
            }
        });
    }
 
    @Override
    public void onStep1Failure(CMException e) {
        //handle error
    }
});
```
* iOS - objC: 
```objC
CSMAccount *account = ...;//get account instance
CSMPinChange *pinChange = [account changePin];
NSData *oldPinData = ...;//derive value from old user pin
CSMPinAuthentication *userAuthOld = [[CSMPinAuthentication alloc] initWithPin:oldPinData];
[pinChange step1WithOldPin:userAuthOld completionHandler:^(NSError *error) {
 
    if (error != nil) {
        //handle error
    }
 
    NSData *newPinData = ...;//derive value from new user pin
    CSMPinAuthentication *userAuthNew = [[CSMPinAuthentication alloc] initWithPin:newPinData];
    [pinChange step2WithNewPin:userAuthNew completionHandler:^(NSError *error) {
        if (error != nil) {
            //handle error
        }
        //success
    }];
}];
```

