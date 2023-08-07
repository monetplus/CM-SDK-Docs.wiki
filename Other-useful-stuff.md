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

### Forgetful keystore (Android)

On some devices, AKS can be wiped by system (details [here](https://doridori.github.io/android-security-the-forgetful-keystore/#sthash.RrjAPiZj.dpbs)). CM SDK is checking exception during initialization and error codes indicating invalid state of AKS can be returned. App can handle these error codes as follows.

_AKS related error codes:_ 
```kotlin
try {
    val result = CMSDKCore.init(this)
    Logger.logDebug(TAG, "result = $result")

    when (result) {
        0 -> {
        // no error 
        }
        
        CMStorageException.ANDROID_KEYSTORE_LOCKED -> {
            Logger.logError(TAG, "Keystore locked")
            startActivity(LockedAksActivity.getStartIntent(this))
            finish()
        }
        
        CMStorageException.ANDROID_KEYSTORE_WIPED -> {
            Logger.logError(TAG, "Keystore wiped")
            startActivity(WipedAksActivity.getStartIntent(this))
            finish()
        }
        
        else -> {
            Logger.logError(TAG, "Another error = $result")
            Toast.makeText(this, R.string.general_error_unable_to_start, Toast.LENGTH_LONG).show()
            finish()
        }
    }
} catch (e: Exception) {
    Logger.logException(e, true)
    Toast.makeText(this, R.string.general_error_unable_to_start, Toast.LENGTH_LONG).show()
    finish()
}

```

Intent for unlock dialog.

_Unlock AKS Intent:_ 
```kotlin
val intent = Intent("com.android.credentials.UNLOCK").apply {
    flags = Intent.FLAG_ACTIVITY_CLEAR_TASK or Intent.FLAG_ACTIVITY_NEW_TASK
}

startActivity(intent)
finish()
```

_Account's data integrity_

To handle case, when app is returning to foreground after AKS was wiped by the system, `CMAccount` has `checkDataIntegrity()` method. Application should call this method in `onResume()` method of activities that are using account's data or calling network services.

### iOS persistent keychain

Data from iOS keychain will not be deleted after app is uninstalled from device (details [here](https://forums.developer.apple.com/thread/36442)). Use flag in user defaults to deactivate all accounts.

_Check for first run:_ 
```ObjC
if UserDefaults.standard.value(forKey: "FirstRun") == nil {
    for account: CSMAccount in CSMAccountsManager.instance().allAccounts() {
        account.deactivateOffline()
    }
     
    let configManager = CSMAccountTypeManager.instance()
    for accountType: String in configManager.allTypes() {
        configManager.removeConfig(forType: accountType)
    }
     
    UserDefaults.standard.set("1strun", forKey: "FirstRun")
    UserDefaults.standard.synchronize()
}
```

