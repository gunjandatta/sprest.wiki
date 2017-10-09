## Getting Started - NodeJS

### Overview
This library contains a "getInfo" method, returning the request information of the request.

### Reference the Script
Reference the [[$REST|Development----$REST Global Variables]] page for details on the $REST variable.
```
const $REST = require("gd-sprest);
```

### Code Example
```
// Create a new generic list.
request = $REST.Web("https://dev.sharepoint.com")
    .Lists().add({
        BaseTemplate: $REST.SPTypes.ListTemplateType.GenericList,
        Title: "New List"
    });

// Log the request information
console.log(request.getInfo());

// Console Output:
// {
//     data: '{"BaseTemplate":100,"Title":"New List","__metadata":{"type":"SP.List"}}',
//     method: 'POST',
//     url: 'https://dev.sharepoint.com'
// }
```