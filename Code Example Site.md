###### [[Back|Home]] [[Properties|Properties Site]]
### Site Properties
* url:string - The site collection relative url
    * If blank, will target the current site collection

### Get the Site
## Browser Console
```
var site = $REST.Site().executeAndWait();
```
## JavaScript
#### Reference the library
```
var $REST = require("gd-sprest");
```
#### Get the current site collection
```
// Get the site
$REST.Site()
    // Execute the request
    .execute(function(site) {
        // Code goes here
    });
```
#### Get the root site collection
```
// Get the root site
$REST.Site("/")
    // Execute the request
    .execute(function(site) {
        // Code goes here
    });
```
## TypeScript
#### Reference the library
```
import { List, Web } from "gd-sprest";
```
#### Get the current site collection
```
// Get the site
(new Site())
    // Execute the request
    .execute(site => {
        // Code goes here
    });
```
#### Get the root site collection
```
// Get the root site
(new Site("/"))
    // Execute the request
    .execute(site => {
        // Code goes here
    });
```