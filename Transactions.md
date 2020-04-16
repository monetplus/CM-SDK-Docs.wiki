Authorization of transactions is the most important part of CM SDK. User can either authorize transactions or reject them. 

On a device with access to internet, authorization can be done using network call to CASE servers. 

There is also method, that does not require internet connection, but requires more user interaction. Integrating application will receive challenge (e.g. time or QR code from web page) and show one-time-password. To authorize a transaction, user have to manually rewrite it to dedicated form shown on web page.

### Transaction - online

Application will work with instances of transaction class. It is designed as immutable class holding basic data about transaction and provides methods for particular operations. If internet connection is available, instances of transactions can be retrieved from server by calling methods on [[account|Accounts]] instance.

_Android:_
```java
CMAccount account = ...;//get account instance
account.getPendingTransactions(context, new CMListeners.Transaction.CMGetPendingTransactionsListener() {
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
account.getTransaction(context, trxId, new CMListeners.Transaction.CMGetTransactionListener() {
 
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
_iOS:_ 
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
There are multiple types of transaction used for various business and internal purposes (e.g. financial transaction, info message). Types are listed in `CMTransaction.Type` and `CSMTransactionType` enums respectively.

Depending on a type of transaction, it can be further processed. Currently, CM SDK supports 4 operations on transactions:

1. authorize with user authentication.
2. confirm without authentication.
3. reject authentication
4. acknowledge that user read info message

Authorization requires some form of authentication - typically by PIN. For more details see [[user authentication|User authentication]] section.

_Android:_
```java
CMAccount account = ...;//get account instance
CMTransaction transaction = ...;// get transaction
CMAuthentication userAuth = ...;// get user authorization instance
 
transaction.authorize(context, account, userAuth, new CMListeners.Transaction.CMTransactionApproveListener() {
    @Override
    public void onTransactionApproveSuccess() {
        // success
    }
 
    @Override
    public void onTransactionApproveFailure(CMException e) {
        // handle error
    }
});
 
transaction.reject(context, account, 0, "random msg", new CMListeners.Transaction.CMTransactionRejectListener() {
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
_iOS:_ 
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
When one these methods is finished, CASE (upon request from another system) can inform callers about user's decision on how to process operation that initiated transaction in CM. 

### Transaction - offline

If device has no connection to network, application can generate a one time password (OTP) for user. He can copy it to a web form to authenticate himself.

To generate one time password (OTP), application has to provide some data challenge and time. Integrating application is responsible for harvesting of a data challenge. Generation of time based (without data) OTPs is possible.

_Android:_
```java
CMAccount account = ...;//get account instance
byte[] data = ...;// data for otp generation
Date date = ...;// date for otp generation
CMAuthentication userAuth = ...;// get user authorization instance
 
account.generateOtp(context, data, userAuth, date, new CMListeners.Otp.CMOtpListener() {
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
_iOS:_ 
```objC
CSMAccount *account = ...;//get account instance
NSData *data = ...;// data for otp generation
NSDate *date = ...;// time for otp generation
id<CSMAuthentication> userAuth = ...;// get user authorization instance
 
NSString *otp = [account generateOtpFromData:data authentication:userAuth date:date ...];
```

### Check for authentication methods

To offer proper authentication type and related UI to user, application can check, which authentication methods are allowed for particular transaction. Supported methods are listed in CMAuthenticationMethod and CSMAuthenticationMethod enums respectively. 

_Android:_
```java
CMTransaction trx = ...;
boolean pinAllowed = trx.isAuthenticationAllowed(CMAuthenticationMethod.PIN);
boolean bioAllowed = trx.isAuthenticationAllowed(CMAuthenticationMethod.BIOMETRICS);
```
_iOS:_ 
```objC
CSMTransaction *trx = ...;
BOOL pinAllowed = [trx isAuthenticationAllowed:pin];
BOOL bioAllowed = [trx isAuthenticationAllowed:biometrics];
```

