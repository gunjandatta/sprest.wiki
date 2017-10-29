### OData Request
#### Browser Console
```
var web = $REST.Web().query({ Expand: ["Fields", "Lists", "RootFolder"], Select: ["*"] }).executeAndWait();
var fields = web.Fields.results;
var lists = web.Lists.results;
var rootFolder = web.RootFolder;
```
#### JavaScript
```
var $REST = require("gd-sprest");

// Get the web
$REST.Web()
    // Query the web
    .query({
        Expand: ["Fields", "Lists", "RootFolder"],
        Select: ["*"]
    })
    // Execute the request
    .execute(function(web) {
        var fields = web.Fields.results;
        var lists = web.Lists.results;
        var rootFolder = web.RootFolder;
    });
```
#### TypeScript
```
import { Web } from "gd-sprest";

// Get the web
(new Web())
    // Query the web
    .query({
        Expand: ["Fields", "Lists", "RootFolder"],
        Select: ["*"]
    })
    // Execute the request
    .execute(web => {
        let fields = web.Fields.results;
        let lists = web.Lists.results;
        let rootFolder = web.RootFolder;
    });
```