###### [[Back|Home]] [[Properties|Properties List]]
## Browser Console
#### Get a list from the current web
```
var list = $REST.List("Site Assets").executeAndWait();
```
#### Get a list on the root web
```
var list = $REST.Web("/").Lists("Site Assets").executeAndWait();
```
#### Query for all libraries
```
var libraries = $REST.Web().Lists().query({ Filter: "BaseTemplate eq 101" }).executeAndWait();
```
#### Query list items
```
var items = $REST.List("Site Assets").Items().query({ Filter: "Title eq 'My Filter'" }).executeAndWait();
```
## JavaScript
#### Reference the library
```
var $REST = require("gd-sprest");
```
#### Get a list from the current web
```
// Get the list
$REST.List("Site Assets")
    // Execute the request
    .execute(function(list) {
        // Code goes here
    });
```
#### Get a list on the root web
```
// Get the root web
$REST.Web("/")
    // Get the list
    .List("Site Assets")
    // Execute the request
    .execute(function(list) {
        // Code goes here
    });
```
#### Query list items
```
// Get the list
$REST.List("Site Assets")
    // Get the items
    .Items()
    // Execute the request
    .execute(function(list) {
        // Code goes here
    });
```
#### Query for all libraries
```
// Get the web
$REST.Web()
    // Get the lists
    .Lists()
    // Query for the libraries
    .query({
        Filter: "BaseTemplate eq 101"
    })
    // Execute the request
    .execute(function(lists) {
        // Parse the lists
        for(var i=0; i<lists.results.length; i++;) {
            var list = lists.results[i];
            // Code goes here
        }
    });
```
#### Query for picture libraries, including their fields and items
```
// Get the web
$REST.Web()
    // Get the lists
    .Lists()
    // Query for the libraries
    .query({
        Expand: ["Fields", "Items"],
        Filter: "BaseTemplate eq 109"
    })
    // Execute the request
    .execute(function(lists) {
        // Parse the lists
        for(var i=0; i<lists.results.length; i++;) {
            var list = lists.results[i];
            var fields = list.Fields.results;
            var items = list.Items.results;

            // Code goes here
        }
    });
```
## TypeScript
#### Reference the library
```
import { List, Web } from "gd-sprest";
```
#### Get a list from the current web
```
// Get the list
(new List("Site Assets"))
    // Execute the request
    .execute(function(list) {
        // Code goes here
    });
```
#### Get a list on the root web
```
// Get the root web
(new Web("/"))
    // Get the list
    .List("Site Assets")
    // Execute the request
    .execute(function(list) {
        // Code goes here
    });
```
#### Query list items
```
// Get the list
(new List("Site Assets"))
    // Get the items
    .Items()
    // Execute the request
    .execute(function(list) {
        // Code goes here
    });
```
#### Query for all libraries
```
// Get the web
(new Web())
    // Get the lists
    .Lists()
    // Query for the libraries
    .query({
        Filter: "BaseTemplate eq 101"
    })
    // Execute the request
    .execute(function(lists) {
        // Parse the lists
        for(let i=0; i<lists.results.length; i++;) {
            let list = lists.results[i];
            // Code goes here
        }
    });
```
#### Query for picture libraries, including their fields and items
```
// Get the web
(new Web())
    // Get the lists
    .Lists()
    // Query for the libraries
    .query({
        Expand: ["Fields", "Items"],
        Filter: "BaseTemplate eq 109"
    })
    // Execute the request
    .execute(function(lists) {
        // Parse the lists
        for(let i=0; i<lists.results.length; i++;) {
            let list = lists.results[i];
            let fields = list.Fields.results;
            let items = list.Items.results;

            // Code goes here
        }
    });
```