###### [[Back|Home]] [[Properties|Properties Web]]
### Web Properties
* url:string - The site relative url
    * If blank, will target the current site

### Get the Web
#### Browser Console
```
var web = $REST.Web().executeAndWait();
```
#### JavaScript
```
var $REST = require("gd-sprest");

// Get the web
$REST.Web()
    // Execute the request
    .execute(function(web) {
        // Code goes here
    });
```
#### TypeScript
```
import { Web } from "gd-sprest";

// Get the web
(new Web())
    // Execute the request
    .execute(function(web) {
        // Code goes here
    });
```