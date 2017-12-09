### Tenant App Catalog
The tenant app catalog is available from the 'Web' property.
* Add(overwrite: _boolean_, url: _string_):_File_ - Method to add an app to the catalog
* AvailableApps(): _TenantApps_ - List available packages from tenant app catalog
* AvailableApps('guid'): _TenantApp_ - Returns an available package from the tenant app catalog
* GetById('guid'): _TenantApp_ - Returns an available package from the tenant app catalog
* SiteCollectionAppCatalogsSites: _any_ - _Need to find the documentation for this property_

### Tenant Apps
* GetById('guid'): _TenantApp_ - Returns an available package from the tenant app catalog

### Tenant App
#### Properties
* AppCatalogVersion: _string_ - The app version.
* CanUpgrade: _boolean_ - Flag indicating an upgrade is available.;
* CurrentVersionDeployed: _boolean_ - Flag indicating if the current version is deployed.
* Deployed: _boolean_ - Flag indicating if the app is deployed.
* ID: _string_ - The app id.
* InstalledVersion: _string_ - The installed version.
* IsClientSideSolution: _boolean_ - Flag indicating if this is a client-side solution.
* Title: _string_ - The app title.
#### Methods
* Deploy() - Enable solution to be available to install to specific sites. This API is designed to be executed in the context of the tenant app catalog site.
* Install() - Install a solution package with specific identifier from tenant app catalog to the site based on URL context. This REST call can be executed in the context of the site where the install operation should happen.
* Remove() - Remove the solution package from the tenant app catalog. This API is designed to be executed in the context of the tenant app catalog site.
* Retract() - Retract solution to be available from the sites. This API is designed to be executed in the context of the tenant app catalog site.
* Uninstall() - Uninstall a solution package from the site. This REST call can be executed in the context of the site where the uninstall operation should happen.
* Upgrade() - Upgrade a solution package from the site to a newer version available in the tenant app catalog. This REST call can be executed in the context of the site where the upgrade operation should happen.

### Examples
#### Browser Console
##### Add an app catalog
```
var catalog = $REST.Web("/sites/appcatalog").TenantAppCatalog().executeAndWait();
```
##### Get the available apps
```
var apps = $REST.Web().TenantAppCatalog().AvailableApps().executeAndWait();
```
##### Get an app by its id
```
var app = $REST.Web().TenantAppCatalog().GetById('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx').executeAndWait();
```
##### Add an app to the Catalog
```
// Get the sppkg file
var fileContent = $REST.Web().getFileByServerRelativeUrl("/sites/dev/siteassets/pkgs/demo.sppkg").content().executeAndWait();

// Note - The content will be a string, since we are executing this synchronously.
// We will need to convert the content to a buffer
var buffer = new ArrayBuffer(fileContent.length * 2);
var bufferView = new Uint16Array(buffer);
for (var i = 0; i < fileContent.length; i++) {
    bufferView[i] = fileContent.charCodeAt(i);
}

// Add the app to the catalog
catalog.Add(true, "demo.sppkg", buffer).executeAndWait();
```
##### App Methods
_Note - The 'Deploy, Retract & Remove' methods need to be executed from the app catalog web context._
```
var apps = $REST.Web().AvailableApps().query({ Filter: "Title eq 'Demo WebPart'"}).executeAndWait();
var app = apps.results ? apps.results[0] : null;
if(app) {
    // Deploy the app
    app.Deploy().executeAndWait();

    // Retract the app
    app.Retract().executeAndWait();

    // Install the app
    app.Install().executeAndWait();

    // Upgrade the app
    app.Upgrade().executeAndWait();

    // Uninstall the app
    app.Uninstall().executeAndWait();

    // Remove the app
    app.Remove().executeAndWait();
}
```
#### JavaScript
##### Reference the library
```
var $REST = require("gd-sprest");
```
##### Get the app catalog
```
// Get the web
$REST.Web()
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Execute the request
    .execute(function(catalog) {
        // Code goes here
    });
```
##### Get the available apps
```
// Get the web
$REST.Web()
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Get the app
    .AvailableApps()
    // Execute the request
    .execute(function(apps) {
        // Parse the apps
        for(let i=0; i<apps.results.length; i++) {
            var app = apps.results[i];

            // Code goes here
        }
    });
```
##### Get an app by its id
```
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
##### Add an app to the catalog
```
// Get the web
$REST.Web()
    // Get the app package
    .getFileByServerRelativeUrl("/sites/dev/siteassets/pkgs/demo.sppkg")
    // Get the content
    .content()
    // Execute the request
    .execute(function(content) {
        // Get the web
        $REST.Web()
            // Get the tenant app catalog
            .TenantAppCatalog()
            // Add the app
            .Add(true, "demo.sppkg")
            // Execute the request
            .execute(function(file) {
                // Additional code goes here
            });
    });
```
##### App Methods
_Note - The 'Deploy, Retract & Remove' methods need to be executed from the app catalog web context._
```
// Get the web
$REST.Web()
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Get the available apps
    .AvailableApps()
    // Query for the app
    .query({
        Filter: "Title eq 'Demo WebPart'"
    })
    // Execute the request
    .execute(function(apps) {
        var app = apps.results[0];

        // Deploy the app
        app.Deploy().execute();

        // Retract the app
        app.Retract().execute();

        // Install the app
        app.Install().execute();

        // Upgrade the app
        app.Upgrade().execute();

        // Uninstall the app
        app.Uninstall().execute();

        // Remove the app
        app.Remove().execute();
    });
```
#### TypeScript
##### Reference the library
```
import { Web } from "gd-sprest";
```
##### Get the app catalog
```
// Get the web
(new Web())
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Execute the request
    .execute(function(catalog) {
        // Code goes here
    });
```
##### Get the available apps
```
// Get the web
(new Web())
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Get the app
    .AvailableApps()
    // Execute the request
    .execute(function(apps) {
        // Parse the apps
        for(let i=0; i<apps.results.length; i++) {
            let app = apps.results[i];

            // Code goes here
        }
    });
```
##### Get an app by its id
```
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
##### Add an app to the catalog
```
// Get the web
(new Web())
    // Get the app package
    .getFileByServerRelativeUrl("/sites/dev/siteassets/pkgs/demo.sppkg")
    // Get the content
    .content()
    // Execute the request
    .execute(function(content) {
        // Get the web
        $REST.Web()
            // Get the tenant app catalog
            .TenantAppCatalog()
            // Add the app
            .Add(true, "demo.sppkg")
            // Execute the request
            .execute(function(file) {
                // Additional code goes here
            });
    });
```
##### App Methods
_Note - The 'Deploy, Retract & Remove' methods need to be executed from the app catalog web context._
```
// Get the web
(new Web())
    // Get the tenant app catalog
    .TenantAppCatalog()
    // Get the available apps
    .AvailableApps()
    // Query for the app
    .query({
        Filter: "Title eq 'Demo WebPart'"
    })
    // Execute the request
    .execute(function(apps) {
        let app = apps.results[0];

        // Deploy the app
        app.Deploy().execute();

        // Retract the app
        app.Retract().execute();

        // Install the app
        app.Install().execute();

        // Upgrade the app
        app.Upgrade().execute();

        // Uninstall the app
        app.Uninstall().execute();

        // Remove the app
        app.Remove().execute();
    });
```