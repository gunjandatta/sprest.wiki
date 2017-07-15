[[Home|Home]]

### Domain Limitation
In order to use the REST api against other site collections, the domain **MUST** be the same. The only exception is an app web, where the REST api is allowed to make requests from the app domain to the SharePoint domain. Refer to the [[Coding in the App Web|Coding-in-the-App-Web]] for additional information.

### Get vs Post Requests
If you are performing a GET request against a different site collection, you don't need to specify the request digest. If you try to execute a POST request against a different site collection, you will most likely get a security error.

```
The security validation for this page is invalid and might be corrupted. Please use your web browser's Back button to try your operation again.
```

The "Request Digest" comes from the "SharePoint:FormDigest" component available on SharePoint pages. The element containing this value can be retrieved by doing the following:
```
document.querySelector("#__REQUESTDIGEST").value
```

If you are executing a POST request to a different site collection, we will need to get the context information of the target web first. Below is an example of getting the list information using CAML query on the root web.

#### JavaScript Example - Query List/Library in the root web using CAML
```
// Get the context information of the root web
$REST.ContextInfo.getWeb("/").execute(function(contextInfo) {
  // The request digest for the root web
  var requestDigest = contextInfo.GetContextWebInformation.FormDigestValue;

  // Get the root web
  (new $REST.Web("/", { requestDigest: requestDigest })
    // Get the 'Site Assets' list
    .Lists("Site Assets")
    // Get the items, based on a CAML query
    .getItemsByQuery("<Query><OrderBy><FieldRef Name='ID' /></OrderBy></Query>")
    // Execute the request
    .execute(function(items) {
      // Code goes here
    });
});
```

#### TypeScript Example - Query List/Library in the root web using CAML
```
import {ContextInfo, Web} from "gd-sprest";

// Get the context information of the root web
ContextInfo.getWeb("/").execute((contextInfo) => {
  // The request digest for the root web
  let requestDigest = contextInfo.GetContextWebInformation.FormDigestValue;

  // Get the root web
  (new Web("/", {requestDigest}))
    // Get the 'Site Assets'
    .Lists("Site Assets")
    // Get the items, based on a CAML query
    .getItemsByQuery("<Query><OrderBy><FieldRef Name='ID' /></OrderBy></Query>")
    // Execute the request
    .execute((items) => {
      // Code goes here
    });
});
```
