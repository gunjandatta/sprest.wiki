###### [[Back|Home]] [[Properties|Properties OData]]
The OData query allows the developer to expand properties, filter and sort the requested data.

## Browser Console
#### Get the web, expanding the field, lists and root folder
```
var web = $REST.Web().query({ Expand: ["Fields", "Lists", "RootFolder"] }).executeAndWait();
var fields = web.Fields.results;
var lists = web.Lists.results;
var rootFolder = web.RootFolder;
```
## JavaScript
#### Reference the library
```
var $REST = require("gd-sprest");
```
#### Get the web, expanding the field, lists and root folder
```
// Get the current web
$REST.Web()
    // Expand the fields, lists and root folder properties
    .query({
        Expand: ["Fields", "Lists", "RootFolder"]
    })
    // Execute the request
    .execute(function(web) {
        var fields = web.Fields.results;
        var lists = web.Lists.results;
        var rootFolder = web.RootFolder;
    });
```
#### Query for picture libraries, including their items
```
// Get the current web
$REST.Web()
    // Get the lists
    .Lists()
    // Query for the picture libraries, including the items
    .query({
        Expand: ["Items"],
        Filter: "BaseTemplate eq 109"
    })
    // Execute the request
    .execute(function(lists) {
        // Parse the lists
        for(var i=0; i<lists.results.length; i++;) {
            var list = lists.results[i];
            var items = list.Items.results;

            // Code goes here
        }
    });
```
## TypeScript
#### Reference the library
```
import { Web } from "gd-sprest";
```
#### Get the web, expanding the field, lists and root folder
```
// Get the current web
(new Web())
    // Expand the fields, lists and root folder properties
    .query({
        Expand: ["Fields", "Lists", "RootFolder"]
    })
    // Execute the request
    .execute(function(web) {
        let fields = web.Fields.results;
        let lists = web.Lists.results;
        let rootFolder = web.RootFolder;
    });
```
#### Query for picture libraries, including their items
```
// Get the current web
(new Web())
    // Get the lists
    .Lists()
    // Query for the picture libraries, including the items
    .query({
        Expand: ["Items"],
        Filter: "BaseTemplate eq 109"
    })
    // Execute the request
    .execute(function(lists) {
        // Parse the lists
        for(let i=0; i<lists.results.length; i++;) {
            let list = lists.results[i];
            let items = list.Items.results;

            // Code goes here
        }
    });
```