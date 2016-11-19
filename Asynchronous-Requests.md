[[Home|SP-REST-Framework]]

The **'done'** method waits for all requests to complete, before executing the callback method.

The **'execute'** method executes the request asynchronously. This method can be executed the following ways:

##### execute(callback)
* _The callback is a function type, which will be executed after the request completes._

##### execute(waitFl)
* _The request will execute after the previous request completes._

##### execute(callback, waitFl)
* _The callback is a function type, which will be executed after the request completes._
* _The request will execute after the previous request completes._
* _Using the waitFl, if the callback returns a promise, the next request will not execute until the callback completes._

##### Example
Get the list items from the 'Dev' list
```
// Get the current web
(new $REST.Web())
    // Get the root folders
    .Folders()
    // Execute the request
    .next<$REST.Types.IWeb>()
    // Get the 'Dev' list
    .Lists("Dev")
    // Get the list item collection
    .Items()
    // Execute the request
    .execute((folders:$REST.Types.IFolders, items:$REST.Types.IListItems) => {
        // Code executed after all requests have completed
    });
```

#### Examples
_**Asynchronous Request**_
```
// Get the current web
(new Web())
    // Execute the request
    .execute(function(web) {
        // Code to execute after the request completes
    });
```

_**Synchronous Request**_
```
var web = (new $REST.Web())
    // Set the flag to execute the request synchronously
    .executeAndWait();
```

_**Multiple Asynchronous Requests**_
```
// Get the current web
(new $REST.Web())
    // Get the Field Collection
    .Fields()
    // Query for all fields with the name of 'Title'
    .query({
        Filter: "Title eq 'Title'"
    })
    // Execute this request
    .execute()
    // Get the 'Dev' List
    .Lists("Dev")
    // Get the items
    .Items()
    // Execute this request
    .execute()
    // Get root folders
    .Folders()
    // Execute the request
    .execute()
    // Wait for the requests to complete
    .done(function(fields, items, folders) {
        // This code will execute after all requests have completed
    });
```

### Fewer Requests to the Server
Having the ability to chain the 'Properties', it allows for the developer to get the target object with one request to the server.

#### Example - Creating a List
##### Synchronously
```
// This will create the web object
var list = (new $REST.Web())
    // Get the list collection
    .Lists()
    // Create a list
    .add({
        BaseTemplate: 100,
        Description: "This is a test list.",
        Title: "Test"
    })
    // Execute the request
    .executeAndWait();
```

##### Asynchronously
```
// This will create the web object
(new $REST.Web())
    // Get the list collection
    .Lists()
    // Create the list
    .add({
        BaseTemplate: 100,
        Description: "This is a test list.",
        Title: "Test"
    })
    // Execute the request
    .execute(function(list) {
        // Additional code goes here
    });
```

#### Example - Query a List
```
// Get the list
var items = (new $REST.List("[List Name]"))
    // Query using OData
    .query({
        // OData properties - Refer to the OData section for additional details
    })
    // Execute the request
    .executeAndWait();

// Example of getting items by a CAML Query
(new $REST.List("Site Assets"))
    // Get the items by a CAML Query
    .getItemsByQuery("<Query><Where><Gt><FieldRef Name='ID' /><Value Type='Integer'>0</Value></Gt></Where></Query>")
    // Execute the request
    .executeAndWait();

// Example of getting items by a CAML View Query
(new $REST.List("Site Assets"))
    // Get the items by a CAML View Query
    .getItems("<View Scope='RecursiveAll'><Query><Where><Eq><FieldRef Name='FileLeafRef' /><Value Type='File'>sprest.js</Value></Eq></Where></Query></View>")
    // Execute the request
    .executeAndWait();
```
