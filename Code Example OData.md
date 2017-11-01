### OData Properties
* Custom:string - Appended to the querystring.
* Expand:Array<string> - The properties to expand.
* Filter:string - The filter.
* GetAllItems:boolean - Flag to get all items. False by default.
    * Use this flag to get past the 5k limit.
    * The result is still limited to the threshold defined for the web application.
* OrderBy:Array<string> - An array of properties to order by.
    * Add " desc" to the property, to reverse the order.
* Select:Array<string> - An array of properties to be selected.
* Skip:number - The number of results to skip.
* Top:number - The max number of results to return.
    * 5000 is the max limit
    * Setting the "GetAllItems" flag will get past the 5k limit.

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