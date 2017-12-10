###### [[Back|Home]] [[Properties|Properties Site]]
### Site Properties
* url:string - The site collection relative url
    * If blank, will target the current site collection

### Get the Site
#### Browser Console
```
var site = $REST.Site().executeAndWait();
```
#### JavaScript
```
var $REST = require("gd-sprest");

// Get the site
$REST.Site()
    // Execute the request
    .execute(function(site) {
        // Code goes here
    });
```
#### TypeScript
```
import { Site } from "gd-sprest";

// Get the site
(new Site()).execute(site => {
    // Code goes here
});
```