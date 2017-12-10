###### [[Back|API - Web]]
## Browser Console
#### Get the current web
```
var web = $REST.Web().executeAndWait();
```
#### Get the root web
```
var web = $REST.Web("/").executeAndWait();
```
#### Query the root web, expanding the fields and content types
```
var web = $REST.Web("/").query({ Expand: ["ContentTypes", "Fields"] }).executeAndWait();
var contentTypes = web.ContentTypes.results;
var fields = web.Fields.results;
```
## JavaScript
#### Reference the library
```
var $REST = require("gd-sprest");
```
#### Get the current web
```
// Get the web
$REST.Web()
    // Execute the request
    .execute(function(web) {
        // Code goes here
    });
```
#### Get the root web
```
// Get the root web
$REST.Web("/")
    // Execute the request
    .execute(function(web) {
        // Code goes here
    });
```
#### Query the root web, expanding the fields and content types
```
// Get the root web
$REST.Web("/")
    // Expand the content types and fields
    .query({
        Expand: ["ContentTypes", "Fields"]
    })
    // Execute the request
    .execute(function(web) {
        var contentTypes = web.ContentTypes.results;
        var fields = web.Fields.results;

        // Code goes here
    });
```
## TypeScript
#### Reference the library
```
import { Web } from "gd-sprest";
```
#### Get the current web
```
// Get the web
(new Web())
    // Execute the request
    .execute(web => {
        // Code goes here
    });
```
#### Get the root web
```
// Get the root web
(new Web())
    // Execute the request
    .execute(web => {
        // Code goes here
    });
```
#### Query the root web, expanding the fields and content types
```
// Get the root web
(new Web())
    // Expand the content types and fields
    .query({
        Expand: ["ContentTypes", "Fields"]
    })
    // Execute the request
    .execute(web => {
        let contentTypes = web.ContentTypes.results;
        let fields = web.Fields.results;

        // Code goes here
    });
```
