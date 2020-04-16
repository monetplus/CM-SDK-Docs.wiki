Since there are different approaches to errors, exceptions and callbacks used in Android (Java) and iOS (objC, swift), CM SDK has to have different methods to communicate that something went wrong in particular method.

### Android

An android version of CM SDK is reporting error states to application using exceptions. `CMException` is super class of all checked exceptions that are used in CM SDK. CM SDK usually sets exception that caused the problem as cause to instances of CMException, so it can be used, checked or inspected if needed.

CMException contains error code, that can be used by application to handle various error states. Subclasses of CMException contains `public static final int` fields with error codes used for particular exception. The only exception to this rule is `CMServerError`, which use codes returned by CASE server. CMError contains definitions and description of these error codes.

Every listener interface for asynchronous methods has exception parameter in failure method. It is used to deliver errors to application from background thread. All asynchronous code in CM SDK is wrapped into try-catch block with `catch(Exception)` as last catch block. It is done to prevent application crashes due to error on background thread. If anything goes wrong, CMException with INTERNAL_ERROR code is returned. Runtime exceptions are not caught.

### iOS

An iOS version of CM SDK is reporting error states to application using errors.
 
 Swift methods are returning errors defined in CSMError enum. Each enum item has associated values that contains error code. Error codes are defined in respective enum for each item. Other associated values are message with description of failure and underlying error that caused failure.

ObjC methods are returning instances of `NSError` with code and domain. CM SDK is using custom domains defined in `CSMConstants.h`. Enums defined in swift are used as error codes for NSError. NSErrors returned from CM SDK may contain error, that caused the problem in userInfo dictionary under `NSUnderlyingErrorKey` key.

Every asynchronous method from CM SDK requires completion block as last parameter. One of parameters for these completion blocks is Swift.Result with CSMError or NSError in ObjC. Caller should check this error before processing other results of particular method.
