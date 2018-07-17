![](https://github.com/monetplus/CM-SDK-Docs/blob/master/Docs/image/CMSDKDummies.png)

# Table of Content
 * [Versions](#Versions)
 * [License](#License)
 * [Preface](#Preface)
 * [Dictionary](#Dictionary)
 * [High level description](#HighLD)
 * [Modules](#Modules)
 * [Threads](#Threads)
 * [Concepts](#Concepts)

# <a name="Versions">Versions</a>

Version | Changes | Author
 :---: | :---: | :---:
 1.0 | first version | MCE
 1.1 | added modules description | MCE
 1.2 | updated configuration description, added user authentication description, added description of OTP generation, minor corrections | MCE
 | | updated proguard rules | MCE

# <a name="License">License</a>

  This document remains the intellectual property of Monet +, a.s. Information contained in this document are subject to business secrets pursuant to § 17 of Act No. 513/1991 Coll. as amended. Duplication and / or transmission of any part of this document to a third party is not allowed without the prior written consent of the authors. Authors of the document agree to use the information listed in this document for the purposes specified in the title of the document.

# <a name="Preface">Preface</a>

[CASE](http://www.casemobile.cz/) is solution from [Monet+](https://www.monetplus.cz/) that is used for client authentication and authorization of some operations. Whole solution is fairly complex and full description is out of scope of this document. However, CASE is supporting multiple methods of authentication and authorization. One of them is called CASE mobile. Essentially it is an application for mobile phones.

Only basic concepts used in CASE mobile applications are explained here. All CASE mobile applications have some common functionality. CASE mobile SDK is library that is encapsulating these common features. This document describes how to utilize them to programmers advantage. After reading this document, reader should be able to use CM SDK and build his own CASE mobile application.

# <a name="Dictionary">Dictionary</a>

Term | Description
--- | ---
SDK | Software Development Kit, library
CM | CASE mobile
CM SDK | CASE mobile SDK
OS | operating system (etc. Android, iOS)

# <a name="HighLD">High level description</a>

Life of any CASE mobile application has two stages. After installation it starts with no data and its functionality is limited. User has to pair it with his identity. This enrollment process is called activation. After successful activation CM is in activated state and can be used for authentication or authorization.

# <a name="Modules">Modules</a>

In fact, CASE mobile SDK is not one library. To provide more flexibility, it is decoupled to multiple modules (or libraries).

   * CM SDK Core - underlying utilities for CASE mobile SDK (storage, cryptography, network, other utilities)
   * CM SDK 4 - main functionality, flow control of CASE processes with API for applications.

There is no need to distinguish between modules in this documentation. Applications rarely use classes or methods that are not from API of CM SDK 4. Therefore we refer to CASE mobile SDK as if it was one library.

# <a name="Threads">Threads</a>

Most of CM SDK work is slow (in terms of threads) and has to be done on background thread. Therefore, these methods are designed with callback for returning results as parameter. Callback contains means for passing successful and error result back to application.

Both Android and iOS version of CM SDK manages what thread will be used for particular part of code. CM SDK will switch to background thread to do hard work and switch back to main thread before calling result callback.

# <a name="Concepts">Concepts</a>

Following subsections will explain ideas behind different parts and concepts of CM SDK. Only general principles are explained here. Low level information (like description of method inputs) are out of scope of this documentation. For details check javadoc and header files.

Documentation also contains code snippets to show usage of particular methods, classes or groups of classes on Android, iOS or both platforms.

Following concepts are described:

 * [[Initialization and config]]
 * [[Accounts]]
 * [[User authentication]]
 * [[Transactions]]
 * [[(De)Activation]]
 * [[Errors]]
 * [[Other useful stuff]]



