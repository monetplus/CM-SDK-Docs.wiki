### Proguard (Android)

Release versions of CM SDK are not fully obfuscated. Naturally, classes from library's API have to stay intact. Rest of obfuscation job is left for integrating application. Almost all classes from CM SDK can be obfuscated with release of an application. Here are rules for proguard that are required by CM SDK:

_Proguard rules:_ 
```java
### General keep rules ###
-keepclassmembers,allowoptimization enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}
 
### Keep CASE mobile SDK Stuff ###
-keep class com.aheaditec.casemobilesdk.core.utils.support.PrngFixes$* { *; }
 
# Keep names - Native method names. Keep all native class/method names.
-keepclasseswithmembers,allowshrinking class * {
 static native <methods>;
 native <methods>;
}
-keep class com.aheaditec.casemobilesdk.core.crypto.algorithms.CMHashHelper {
 public static native byte[] deriveKeyNat(byte[], byte[], int, int, int);
}
```

 **Beware of rule that is excluding non-application classes from obfuscation. If you have one, do not exclude CM SDK classes from obfuscation and modify the rule according to the next snippet.**

_Don't exclude CM SDK classes:_ 
```java
-keepnames class !com.example.app.**, !com.aheaditec.casemobilesdk.** { *; }
```

### Account's data integrity

To handle case, when app is returning to foreground after AKS was wiped by the system, `CMAccount` has `checkDataIntegrity()` method. Application should call this method in `onResume()` method of activities that are using account's data or calling network services.

### iOS persistent keychain

Data from iOS keychain will **not** be deleted after app is uninstalled from device (details [here](https://forums.developer.apple.com/thread/36442)). Apps can use feature of CoreUtilities to detect & react to this behaviour (i.e. deactivate all accounts).

_Check for first run:_ 
```Swift
import CoreUtilities

guard case .success(.common) = StartState.getActual(groupName: nil) else {
    AccountsManager().all().forEach({ $0.deactivateOffline() })

    let configManager = AccountTypeManager()
    for accountType: String in configManager.allTypes() {
        configManager.remove(type: accountType)
    }

    CSMUtils.resetKeychain()

    StartState.reinit(groupName: nil).mapError { ... // Handle error }
}

// Continue with normal application run
```

