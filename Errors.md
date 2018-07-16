

Since there are different approaches to errors, exceptions and callbacks used in Android (Java) and iOS (objC, swift), CM SDK have to have different methods to communicate that something went wrong in CM SDK.

### Android

Android CM SDK is reporting error states to application using exceptions. `CMException` is super class of all checked exceptions that are used in CM SDK. CM SDK usually sets exception that caused the problem as cause to instances of CMException, so it can be used, checked or inspected if needed.

CMException contains error code, that can be used by application to handle various error states. Subclasses of CMException contains `public static final int` fields with error codes used for particular exception. The only exception to this rule is `CMServerError`, which use [CASE server error codes](https://confluence.monetplus.cz/pages/viewpage.action?pageId=26320791).

Every listener interface for asynchronous methods has exception parameter in failure method. It is used to deliver errors to application from background thread. All asynchronous code in CM SDK is wrapped into try-catch block with `catch(Exception)` as last catch block. It is done to prevent application crashes due to error on background thread. It anything goes wrong, CMException with INTERNAL_ERROR code is returned. Runtime exceptions are not catched.

### iOS

iOS CM SDK is reporting error states to application using errors. By default, `NSError` in iOS has code and domain. CM SDK is using custom domains defined in `CSMConstants.h`. Error codes are also defined there in one enum for each domain. Errors returned from CM SDK may contain error, that caused the problem in userInfo dictionary under `NSUnderlyingErrorKey` key.

Every asynchronous methods from CM SDK require completion block as last parameter. One of parameters for these completion blocks is NSError. Caller should check this error before processing other results of particular method.
