Authorization of transactions is most important part of CM SDK. User can either authorize transactions or reject them. Authorization usually requires some form of [[user authentication|User authentication]] - typically by PIN.

### Transaction

Application will work with instances of transaction class. It is designed as immutable class holding basic data about transaction and provides methods for particular operations. Instances of transactions can be retrieved from server by calling methods on [[account|Accounts]] instance.

_Android - activation:_
```java
CMAccount account = ...;//get account instance
account.getPendingTransactions(mContext, new CMListeners.Transaction.CMGetPendingTransactionsListener() {
    @Override
    public void onGetPendingTransactionsSuccess(CMTransaction[] cmTransactions) {
        // handle transactions
    }
 
    @Override
    public void onGetPendingTransactionsFailure(final CMException e) {
        // handle error
    }
});
 
String trxId = ...; //get transaction id
account.getTransaction(mContext, trxId, new CMListeners.Transaction.CMGetTransactionListener() {
 
    @Override
    public void onGetTransactionSuccess(CMTransaction cmTransaction) {
        // handle transaction
    }
 
    @Override
    public void onGetTransactionFailure(CMException e) {
        // handle error
    }
});
```
_iOS - activation:_ 
```objC
CSMAccount *account = ...;//get account instance
[account getPendingTransactionsWithCompletionHandler:^(NSError *error, NSArray<CSMTransaction *> *transactions) {
        if (error != nil) {
            // handle error
        }
        // handle transactions
    }];
 
NSString *trxId = ...;//get transaction id
[account getTransactionWithId:trxId completionHandler:^(NSError *error, CSMTransaction *transaction) {
        if (error != nil) {
            //handle error
        }
        // handle transaction
    }];
```

Currently CM SDK supports 3 operations on transactions:

1. authorize (with pin)
2. confirm (authorize without pin)
3. reject

_Android - activation:_
```java
CMAccount account = ...;//get account instance
CMTransaction transaction = ...;// get transaction
CMAuthentication userAuth = ...;// get user authorization instance
 
transaction.authorize(mContext, account, userAuth, new CMListeners.Transaction.CMTransactionApproveListener() {
    @Override
    public void onTransactionApproveSuccess() {
        // success
    }
 
    @Override
    public void onTransactionApproveFailure(CMException e) {
        // handle error
    }
});
 
transaction.reject(mContext, account, 0, "random msg", new CMListeners.Transaction.CMTransactionRejectListener() {
    @Override
    public void onTransactionRejectSuccess() {
        // success
    }
 
    @Override
    public void onTransactionRejectFailure(CMException e) {
        // handle error
    }
});
```
_iOS - activation:_ 
```objC
CSMAccount *account = ...;//get account instance
CSMTransaction *trx = ...;// get transaction
id<CSMAuthentication> userAuth = ...;// get user authorization instance
 
[trx authorizeWithAccount:account authentication:userAuth completionHandler:^(NSError *error) {
    if (error != nil) {
        // handle error
    }
 
    // success
}];
 
[trx rejectWithAccount:account rejectionCode:0 rejectionMessage:@"random msg" completionHandler:^(NSError *error) {
    if (error != nil) {
        // handle error
    }
 
    // success
}];
```

### One time passwords

If device has no connection to network, application can generate one time password (OTP) for user. He can copy it to web form to authenticate himself.

To generate OTP application have to provide time and can provide some data input. Generation of time based (without data) OTPs is possible.

_Android - activation:_
```java
CMAccount account = ...;//get account instance
byte[] data = ...;// data for otp generation
Date date = ...;// date for otp generation
CMAuthentication userAuth = ...;// get user authorization instance
 
account.generateOtp(mContext, data, userAuth, date, new CMListeners.Otp.CMOtpListener() {
    @Override
    public void onGenerateOtpSuccess(String otp) {
        // success
    }
 
    @Override
    public void onGenerateOtpFailure(CMException error) {
        // handle error
    }
});
```
_iOS - activation:_ 
```objC
CSMAccount *account = ...;//get account instance
NSData *data = ...;// data for otp generation
NSDate *date = ...;// time for otp generation
id<CSMAuthentication> userAuth = ...;// get user authorization instance
 
NSString *otp = [account generateOtpFromData:data authentication:userAuth date:date ...];
```

### Check for authentication methods

To offer proper authentication method to user, application can check which methods are allowed for particular transaction.

_Android - activation:_
```java
CMAccount account = ...;//get account instance
CMTransaction transaction = ...;// get transaction
CMAuthentication userAuth = ...;// get user authorization instance
 
transaction.authorize(mContext, account, userAuth, new CMListeners.Transaction.CMTransactionApproveListener() {
    @Override
    public void onTransactionApproveSuccess() {
        // success
    }
 
    @Override
    public void onTransactionApproveFailure(CMException e) {
        // handle error
    }
});
 
transaction.reject(mContext, account, 0, "random msg", new CMListeners.Transaction.CMTransactionRejectListener() {
    @Override
    public void onTransactionRejectSuccess() {
        // success
    }
 
    @Override
    public void onTransactionRejectFailure(CMException e) {
        // handle error
    }
});
```
_iOS - activation:_ 
```objC
CSMAccount *account = ...;//get account instance
CSMTransaction *trx = ...;// get transaction
id<CSMAuthentication> userAuth = ...;// get user authorization instance
 
[trx authorizeWithAccount:account authentication:userAuth completionHandler:^(NSError *error) {
    if (error != nil) {
        // handle error
    }
 
    // success
}];
 
[trx rejectWithAccount:account rejectionCode:0 rejectionMessage:@"random msg" completionHandler:^(NSError *error) {
    if (error != nil) {
        // handle error
    }
 
    // success
}];
```

### One time passwords

If device has no connection to network, application can generate one time password (OTP) for user. He can copy it to web form to authenticate himself.

To generate OTP application have to provide time and can provide some data input. Generation of time based (without data) OTPs is possible.

_Android - activation:_
```java
CMTransaction trx = ...;
boolean pinAllowed = trx.isAuthenticationAllowed(CMAuthenticationMethod.Pin);
boolean fpAllowed = trx.isAuthenticationAllowed(CMAuthenticationMethod.Fingerprint);
```
_iOS - activation:_ 
```objC
CSMTransaction *trx = ...;
BOOL pinAllowed = [trx isAuthenticationAllowed:CSMAuthenticationMethodPin];
BOOL fpAllowed = [trx isAuthenticationAllowed:CSMAuthenticationMethodFingerprint];
```
