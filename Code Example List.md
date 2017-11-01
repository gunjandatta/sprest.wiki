### Site Properties
* name:string - The list title.
    * This value is required.

### Get the List
#### Browser Console
```
var list = $REST.List("Site Assets").executeAndWait();
```
#### JavaScript
```
var $REST = require("gd-sprest");

// Get the 'Site Assets' library
$REST.List("Site Assets")
    // Execute the request
    .execute(function(list) {
        // Code goes here
    });
```
#### TypeScript
```
import { List } from "gd-sprest";

// Get the 'Site Assets' library
(new List("Site Assets")).execute(list => {
    // Code goes here
});
```