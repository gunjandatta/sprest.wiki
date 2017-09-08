[[Home|Home]]

### Content Type
_**List**_
```
// Get the 'Document' content type in the 'Documents' library
var ct = $REST.List("Document")
    .ContentTypes()
    .getByName("Documents")
    .executeAndWait();
```

_**Web**_
```
// Get the 'Item' content type in the current web
var ct = $REST.Web()
    .ContentTypes()
    .getByName("Item")
    .executeAndWait();
```

### Content Types
_**List**_
```
// Get the content types in the 'Documents' library
var cts = (new $REST.List("documents"))
    .ContentTypes()
    .executeAndWait();
```

_**Web**_
```
// Get the content types in the current web
$REST.Web()
    .ContentTypes()
    .execute(function(cts) {
        // Additional code goes here
    })
```

### Field
_**List**_
```
var field = $REST.List("documents")
    .Fields("Title")
    .executeAndWait();
```

_**Web**_
```
$REST.Web()
    .Fields("Title")
    .execute(function(field) {
        // Additional code goes here
    });
```

### Fields
_**List**_
```
var fields = $REST.List("documents")
    .Fields()
    .executeAndWait();
```

_**Web**_
```
$REST.Web()
    .Fields()
    .execute(function(fields) {
        // Additional code goes here
    });
```

### File
_**List**_
#### Asynchronously
```
$REST.List("Documents")
    .RootFolder()
    .Folders("forms")
    .Files("EditForm.aspx")
    .execute(function(file) {
        // Additional code goes here
    })
```

#### Synchronously
```
var file = $REST.List("Documents")
    .RootFolder()
    .Folders("forms")
    .Files("editform.aspx")
    executeAndWait();
```

_**Web**_
```
var file = $REST.Web()
    .getFileByServerRelativeUrl("/sites/dev/shared documents/forms/editform.aspx")
    .executeAndWait();
```

### Files
_**List**_
```
var files = $REST.List("documents")
    .RootFolder()
    .Files()
    .executeAndWait();

// Get a specific folder's files
var folders = $REST.Web()
    .getFolderByServerRelativeUrl("/sites/dev/shared documents/forms")
    .Files()
    .executeAndWait();
```

_**Web**_
```
var files = $REST.Web()
    .Files()
    .executeAndWait();
```

### Folder
_**List**_
```
var folder = $REST.List("Documents")
    .RootFolder("Forms")
    .executeAndWait()
```

_**Web**_
```
var folder = $REST.Web()
    .getFolderByServerRelativeUrl("/sites/dev/shared documents/forms")
    .executeAndWait();
```

### Folders
_**List**_
```
// Get the root folders of the library
var folders = $REST.List("documents")
    .Folders()
    .executeAndWait();

// Get a specific folder's sub-folder
var folders = $REST.Web()
    .getFolderByServerRelativeUrl("/sites/dev/shared documents/forms")
    .Folders()
    .executeAndWait();
```

_**Web**_
```
var folders = $REST.Web()
    .Folders()
    .executeAndWait();
```

### List
```
var list = $REST.List("documents").executeAndWait();
```

### Lists
```
var lists = $REST.Web()
    .Lists()
    .executeAndWait();
```

### List Item
```
var item = $REST.List("documents")
    .Items(1)
    .executeAndWait();
```

### List Items
_**All Items**_
```
var items = $REST.List("documents")
    .Items()
    .executeAndWait();
```

_**CAML Query**_
```
$REST.List("documents")
    // Get the items
    .getItemsByQuery("<Query><Where><Gt><FieldRef Name='ID' /><Value Type='Integer'>0</Value></Gt></Where></Query>")
    // Execute after the request completes
    .execute(function(items)) {
        // Code goes here
    }
```

### Role Assignments
_**List**_
```
var roleAssignments = $REST.List("documents")
    .RoleAssignments()
    .executeAndWait();
```

_**Web**_
```
var roleAssignments = $REST.Web()
    .RoleAssignments()
    .executeAndWait();
```

### Role Definitions
```
var roleDefinitions = $REST.List("documents")
    .RoleDefinitions()
    .executeAndWait();
```

### Site
```
var site = $REST.Site().execute();
```

### Site Groups
```
var siteGroups = $REST.Web()
    .SiteGroups()
    .executeAndWait();
```

### User Custom Actions
_**Site**_
```
var customActions = $REST.Site()
    .UserCustomActions()
    .executeAndWait();
```

_**Web**_
```
var customActions = $REST.Web()
    .UserCustomActions()
    .executeAndWait();
```

### Users
```
var users = $REST.Web()
    .Users()
    .executeAndWait();
```

### View
```
var view = $REST.List("dev")
    .Views()
    .query({
        Filter: "Name eq 'All Items'"
    })
    .executeAndWait();
```

### Views
```
var views = $REST.List("documents")
    .Lists()
    .executeAndWait();
```

### Web
```
var web = $REST.Web().executeAndWait();
```
