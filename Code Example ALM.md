### Get the Tenant App Catalog
TO DO - Test the latest code and update this wiki page afterwards.

#### Browser Console
```
var web = $REST.Web().TenantAppCatalog().executeAndWait();
```
#### JavaScript
```
var $REST = require("gd-sprest");

// Get the web
$REST.Web()
    // Get the tenant app catalog
    .TenantAppCatalog()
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
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Execute the request
    .execute(function(web) {
        // Code goes here
    });
```