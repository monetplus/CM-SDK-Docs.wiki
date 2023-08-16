### Account type

By running activation multiple times, several accounts will be created. Every account has some type. Accounts with the same type share network configuration.

Application can use `AccountTypeManager` to get instances of existing types, or store modified configuration for existing account type.

_Android:_
```java
String server = "test.case.server.com";
String networkConfigJSON = "{\n" +
        "    \"endpoints\":{\n" +
        "      \"casemsNoAuth\":\"https://" + server + "/casems/v4/\",\n" +
        "      \"casemsAuth\":\"https://" + server + "/casems/v4/\"\n" +
        "    }\n" +
        "  }";
// or create `EndpointSet` instance with 2 URLs.
CMNetworkConfig network = new CMNetworkConfig(new JSONObject(networkConfigJSON));
CMAccountType type = new CMAccountType("com.case.mobile", network);
 
CMAccountTypeManager manager = new CMAccountTypeManager(context);
manager.put(type);
```
_iOS:_ 
```swift
let server = "test.case.server.com"
let endpoint = "https://\(server)/casems/v4"
let casemsNoAuthUrl = URL(string: endpoint)!
let casemsAuthUrl = URL(string: endpoint)!
let networkConfig = NetworkConfig(endpointURLAuth: casemsAuthUrl, endpointURLNoAuth: casemsNoAuthUrl)
let accountType = AccountType(type: "com.case.mobile", tenant: nil, networkConfig: networkConfig!)

AccountTypeManager().put(accountType)
```
