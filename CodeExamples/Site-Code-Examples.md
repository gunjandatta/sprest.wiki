## [[Back|Site]]
## Browser Console
#### Get the site collection
```
var site = $REST.Site().executeAndWait();
```
#### Get the root site collection
```
var site = $REST.Site("/").executeAndWait();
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