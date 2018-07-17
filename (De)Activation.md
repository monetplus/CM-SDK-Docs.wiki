Process of pairing identity of user with application that is using CM SDK is called activation. During this process, data needed for [[account instance|Accounts]] are created (or received) and stored to storage.

Process of activation consist of multiple steps. At least 3 steps are required to perform activation, but it can contain more optional steps.

Usually, identity of an user is verified using activation code, that is delivered by some independent channel and can have multiple parts. In the activation process user should enter his PIN that will be used as knowledge factor for authentication later in activated application.

### Activation

Class that is managing activation process is called `Activation`. It has method for both mandatory and optional activation steps. All steps have to be perform in proper order and on the same instance of the class. Mandatory steps are changing the state of an instance, optional steps do not.

Mandatory steps are:

* init - initializes session
* <a name="(De)ActivationConfirm">confirm</a> - verifies last part of activation code
* finish - checks if all generated data are correct and stores them

Optional steps are (one of them can be used between init and confirm):

* verify pin - perform used authentication (usable only if user already has PIN)
* verify activation code - verifies part of activation code

  _Android - activation:_
```java
CMAccountType type = ...; // get account type instance
CMActivation act = CMActivation.instance(mContext);
 
act.init("nick", type, null, new CMListeners.Activation.CMInitListener() {
    @Override
    public void onInitSuccess(JSONObject data) {
        // continue with activation process
    }
 
    @Override
    public void onInitFailure(CMException error) {
        //handle error
    }
});
//...
String activationCode = ...;//get activation code from user
act.verifyActivationCode(activationCode, CMConstants.ACTIVATION_CODE_TYPE_AC_CC, new CMListeners.Activation.CMVerifyACListener() {
    @Override
    public void onVerifyACSuccess(JSONObject appData) {
        // continue with activation process
    }
 
    @Override
    public void onVerifyACFailure(CMException error) {
        //handle error
    }
});
//...
byte[] pin = ...;//derive value from user pin
CMPinAuthentication cmPinAuthentication = CMPinAuthentication.instanceForPin(pin);
act.verifyPin("nick", cmPinAuthentication, new CMListeners.Activation.CMUpdateListener() {
    @Override
    public void onUpdateSuccess() {
        // continue with activation process
    }
 
    @Override
    public void onUpdateFailure(CMException error) {
        //handle error
    }
});
//...
String activationCode = ...;//get activation code from user
act.confirm(null, activationCode,  CMConstants.ACTIVATION_CODE_TYPE_OTP, EnumSet.of(AuthenticationMethod.PIN, AuthenticationMethod.FINGERPRINT), new CMListeners.Activation.CMConfirmListener() {
    @Override
    public void onConfirmSuccess(JSONObject appData) {
        // continue with activation process
    }
 
    @Override
    public void onConfirmFailure(CMException error) {
        //handle error
    }
});
//...
act.finish(cmPinAuthentication, new CMListeners.Activation.CMFinishListener() {
    @Override
    public void onFinishSuccess(JSONObject appData) {
        // finish activation process
    }
 
    @Override
    public void onFinishFailure(CMException error) {
        //handle error
    }
});
```
 _iOS - activation:_ 
```objC
CSMAccountConfig *config = ; // get account config instance
CSMActivation *act = [CSMActivation instance];
 
[act initWithNickname:@"nick" accountConfig:config clientCertConfig:nil completionHandler:^(NSError *error1, NSDictionary *appData) {
    // handle error or continue with activation process
}];
//...
[act verifyActivationCode:@"12345" activationCodeType:CSM_ACTIVATION_CODE_TYPE_AC_CC completionHandler:^(NSError * _Nullable error4, NSDictionary *appData) {
    // handle error or continue with activation process
}];
//...
NSData *pinData = ;// derive value from user pin
CSMPinAuthentication *userAuth = [[CSMPinAuthentication alloc] initWithPin:pinData];
[act verifyPinWithNickname:nickname userAuth:userAuth completionHandler:^(NSError * _Nullable error4) {
    // handle error or continue with activation process
}];
//...
[act confirmWithAppId:nil activationCode:@"67890" activationCodeType:CSM_ACTIVATION_CODE_TYPE_OTP requestedAuthenticationMethods:(CSMAuthenticationMethodPin|CSMAuthenticationMethodFingerprint) completionHandler:^(NSError *error2, NSDictionary *appData) {
    // handle error or continue with activation process   
}];
//...
[act finishWithPin:userAuth completionHandler:^(NSError *error3, NSDictionary *appData) {
    // handle error or continue with activation process
}];
```

### Deactivation

User may want to unpair his identity from application. In that case account data should be removed from application. It can be done using deactivate methods for two types of deactivation:

* offline - just delete account data from internal storage in SDK
* online - notify CASE server that this instance should be deactivated

  _Android - activation:_
```java
CMAccount account = ...;//get account instance
account.deactivateOnline(context, null, true, new CMListeners.Maintenance.CMDeactivateListener() {
 
    @Override
    public void onDeactivationSuccess() {
        // device has been deleted from server, we have to clear local data
        boolean deactivated = account.deactivateOffline(context);
    }
 
    @Override
    public void onDeactivationFailure(CMException e) {
        //handle error
    }
});
```
 _iOS - activation:_ 
```objC
CSMAccount *account = ...;//get account instance
[account deactivateOnlineFromAppId:nil forceDeactivation:true completionHandler:^(NSError * _Nullable error) {
    if (error != nil) {
        //handle error
    }
 
    // device has been deleted from server, we have to clear local data
    [account deactivateOffline];
}];
```

### Account type

By running activation multiple times, several accounts will be created. Every account has some type. Accounts with same type share network configuration.

Application can use `AccountTypeManager` to get instances of existing types, or store modified configuration for existing account type.

  _Android - activation:_
```java
String server = "test.case.server.com";
String cert = "<base64CertData>";
String networkConfigJSON = "{\n" +
        "    \"endpoints\":{\n" +
        "      \"casemsNoAuth\":\"https://" + server + "/casems/v4/\",\n" +
        "      \"casemsAuth\":\"https://" + server + "/casems/v4/\"\n" +
        "    },\n" +
        "    \"serverCerts\":[\"" + cert + "\"]" +
        "  }";
CMNetworkConfig network = new CMNetworkConfig(new JSONObject(networkConfigJSON));
CMAccountType type = new CMAccountType("cm_documentation", network);
 
CMAccountTypeManager manager = new CMAccountTypeManager(mContext);
manager.put(type);
```
 _iOS - activation:_ 
```objC
NSString *server = @"https://test.case.server.com";
NSString *cert = @"<base64CertData>";
 
NSString *configStr = [NSString stringWithFormat:@"{\"endpoints\":{\"casemsNoAuth\":\"%@/casems/v4/\",\"casemsAuth\":\"%@/casems/v4/\"},\"serverCerts\":[\"%@\"]}", ip, ip, cert];
NSData *configData = [configStr dataUsingEncoding:NSUTF8StringEncoding];
NSDictionary *configDict = [NSJSONSerialization JSONObjectWithData:configData options:0 error:nil];   
CSMNetworkConfig *networkConfig = [[CSMNetworkConfig alloc] initFromDictionary:configDict];
CSMAccountConfig *config = [[CSMAccountConfig alloc] initWithType:@"cm_documentation" networkConfig:networkConfig];
 
[[CSMAccountTypeManager instance] putConfig:config];
```

### Unblocking

After few unsuccessful authentication attempts, CASE server will block application instance and for the time it is blocked, it can't be used to authorize transaction. Application can start unblocking flow, which will unlock particular instance. Unblocking flow is same as activation flow, but instead of init step, it should be started by initUblock step on Activation instance.


  _Android - activation:_
```java
CMActivation act = CMActivation.instance(mContext);
CMAccount account = ...;//get account instance
act.initUnblock(account, "nick", null, new CMListeners.Activation.CMInitListener() {
    @Override
    public void onInitSuccess(JSONObject data) {
        // continue with unblocking process
    }
 
    @Override
    public void onInitFailure(CMException error) {
        //handle error
    }
});
 
// rest is the same as activation
```
 _iOS - activation:_ 
```objC
CSMActivation *act = [CSMActivation instance];
CSMAccount *account = ...;//get account instance
[act initUnblockWithAccount:account nickname:@"nick" clientCertConfig:nil completionHandler:^(NSError *error1, NSDictionary *appData) {
    // handle error or continue with activation process
}];
 
// rest is the same as activation
```

### AppData

In few cases, there is an `appData` parameter in callback method. It is used to transfer data - not related to activation of an account, but required by application - from server to application.
