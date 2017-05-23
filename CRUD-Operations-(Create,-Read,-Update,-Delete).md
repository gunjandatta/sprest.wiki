[[Home|Home]]

### Read List Item
The examples below will demonstrate how to get a list item by it's "ID".

**JavaScript**
```
// Get the list
(new $REST.List("[Name of List]"))
   // Get the item
   .Items([Item ID])
   // Execute the request
   .execute(function(item) {
      // Code goes here
   });
```

**TypeScript**
```
import {List} from "gd-sprest";

// Get the list
(new List("[Name of List]"))
   // Get the item
   .Items([Item ID])
   // Execute the request
   .execute((item) => {
      // Code goes here
   });
```

### Read List Items
The examples below will demonstrate how to query a list using an OData Query. Refer to [[OData Query|OData-Query]] for more information.

**JavaScript**
```
// Get the list
(new $REST.List("[Name of List]"))
   // Get the items
   .Items()
   // Set the query
   .query({
      OrderBy: ["Created desc", "Title"],
      Select: ["*"]
   })
   // Execute the request
   .execute(function(items) {
      // Parse the items
      for(var i=0; i<items.results.length; i++) {
         // Code goes here
      }
   });
```

**TypeScript**
```
import {List} from "gd-sprest";

// Get the list
(new List("[Name of List]"))
   // Get the items
   .Items()
   // Set the query
   .query({
      OrderBy: ["Created desc", "Title"],
      Select: ["*"]
   })
   // Execute the request
   .execute((items) => {
      // Parse the items
      for(let i=0; i<items.results.length; i++) {
         // Code goes here
      }
   });
```

### Delete
The examples below will demonstrate how to delete a list item.

**JavaScript**
```
// Get the list
(new $REST.List("[Name of List]"))
   // Get the item to delete
   .Items([Item ID])
   // Execute the request
   .execute(function(item) {
      // Delete the item
      item.delete().execute(function(response) {
         // Item was deleted
      });
   });
```

**TypeScript**
```
import {List} from "gd-sprest";

// Get the list
(new List("[Name of List]"))
   // Get the item to delete
   .Items([Item ID])
   // Execute the request
   .execute((item) => {
      // Delete the item
      item.delete().execute((response) => {
         // Item was deleted
      });
   });
```

### Create (Simple)
The examples below will demonstrate how to create a list item.

**JavaScript**
```
// Get the list
(new $REST.List("[Name of List]"))
   // Get the items
   .Items()
   // Add the item
   .add({
      Title: "Create a new item",
      [InternalFieldName]: [Value]
   })
   // Execute the request
   .execute(function(item) {
      // Ensure the item exists
      if(item.existsFl) {
         // Code goes here
      }
   });
```

**TypeScript**
```
import {List} from "gd-sprest";

// Get the list
(new List("[Name of List]"))
   // Get the items
   .Items()
   // Add the item
   .add({
      Title: "Create a new item",
      [InternalFieldName]: [Value]
   })
   // Execute the request
   .execute((item) => {
      // Ensure the item exists
      if(item.existsFl) {
         // Code goes here
      }
   });
```

### Create (Advanced)
The examples below will demonstrate how to create a list item. It's important to note that the "ListItemEntityTypeFullName" property of the list is required for complex fields. The library will automatically check the parent (List) object for this information, so you won't need to. The "List" object will need to be executed to ensure it's available. We will utilize the "execute after previous request" flag of the execute method to ensure the list properties are available at the time of creation.

**JavaScript**
```
// Get the list
var list = (new $REST.List("[Name of List]"))
   // Execute the request
   .execute();

// Get the list item collection
list.Items()
   // Add the item
   .add({
      Title: "Create a new item",
      InternalFieldName: Value
   })
   // Execute the request
   .execute(function(item) {
      // Ensure the item exists
      if(item.existsFl) {
         // Code goes here
      }
   // Note - Set the flag to ensure the create request is executed after the request to get the list.
   }, true);

// Wait for all requests to complete
list.done(function(list, item) {
  // Code goes here
});
```

**TypeScript**
```
import {List} from "gd-sprest";

// Get the list
let list = (new List("[Name of List]"))
   // Execute the request
   .execute();

// Get the list item collection
list.Items()
   // Add the item
   .add({
      Title: "Create a new item",
      InternalFieldName: Value
   })
   // Execute the request
   .execute(function(item) {
      // Ensure the item exists
      if(item.existsFl) {
         // Code goes here
      }
   // Note - Set the flag to ensure the create request is executed after the request to get the list.
   }, true);

// Wait for all requests to complete
list.done((list, item) => {
  // Code goes here
});
```

### Update
The examples below will demonstrate how to update a list item. The item's existing metadata will be used when updating the item, so there is no need to get the list information prior to making an update for a "Complex Field" type.

**JavaScript**
```
// Get the list
(new $REST.List("[Name of List]"))
   // Get the item to delete
   .Items([Item ID])
   // Execute the request
   .execute(function(item) {
      // Update the item
      item.update({
         Title: "Updated Title",
         [Internal Field Name]: [Field Value]
      })
      // Execute the request
      .execute(function(response) {
         // Item was updated
      });
   });
```

**TypeScript**
```
import {List} from "gd-sprest";

// Get the list
(new List("[Name of List]"))
   // Get the item to delete
   .Items([Item ID])
   // Execute the request
   .execute((item) => {
      // Update the item
      item.update({
         Title: "Updated Title",
         [Internal Field Name]: [Field Value]
      })
      // Execute the request
      .execute((response) => {
         // Item was updated
      });
   });
```