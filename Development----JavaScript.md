## Getting Started - JavaScript

### Reference the Script
Reference the [[$REST|Development----$REST Global Variable]] page for details on the $REST variable.
```
var $REST = require("gd-sprest");
```

### Code Example
```
// Get the current web and lists
$REST.Web().query({
    Expand: ["Lists"]
}).execute(function(web) {
    // Parse the lists
    for(var i=0; i<web.Lists.results.length; i++) {
        var list = web.Lists.results[i];
    }
});
```