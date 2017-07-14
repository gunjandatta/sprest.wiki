[[Home|Home]]

When coding in the app web, there is a global flag that can be utilized to target the host web by default.

### Global Flag
#### DefaultRequestToHostWebFl
*Note - This value is false by default*
```
$REST.DefaultRequestToHostWebFl = true;
```

#### JavaScript Example
```
// Get the app web
(new $REST.Web()).execute(function(web) {
  // Code goes here
});

// Get the root web of the site collection
$REST.DefaultRequestToHostFl = true;
(new $REST.Web($REST.ContextInfo.siteServerRelativeUrl)).execute(function(hostWeb) {
  // Code goes here
});
```

#### TypeScript Example
```
import {ContextInfo, Web} from "gd-sprest";

// Get the app web
(new Web()).execute((web) => {
  // Code goes here
});

// Get the root web
(new Web(ContextInfo.siteServerRelativeUrl)).execute((web) => {
  // Code goes here
});
```