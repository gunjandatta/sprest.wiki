### Tenant App Catalog Properties
* AvailableApps - List available packages from tenant app catalog
* AvailableApps('guid') - Returns an available package from the tenant app catalog
* SiteCollectionAppCatalogsSites - _Need to find the documentation for this property_

#### Browser Console
```
var apps = $REST.Web().TenantAppCatalog().AvailableApps().executeAndWait();
```
#### JavaScript
```
var $REST = require("gd-sprest");

// Get the web
$REST.Web()
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Get the app
    .AvailableApps('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx')
    // Execute the request
    .execute(function(app) {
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
    // Get the app
    .AvailableApps('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx')
    // Execute the request
    .execute(function(app) {
        // Code goes here
    });
```