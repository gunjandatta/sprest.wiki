[[Home|Home]]

### Server-Side Code Example
```
// Get the current web
SPWeb web = SPContext.Current.Web;

// Add a list
Guid listId = web.Lists.Add("Dev", "List used for development.", SPListTemplateType.GenericList);
SPList list = web.Lists["Dev"];

// Add 10 items to the list
for (int i = 0; i < 10; i++)
{
    // Create an item
    SPListItem item = list.Items.Add();
    item["Title"] = "Dev " + (i + 1);
    item.Update();
}

// Write the list to the page
RenderList(list);
```

### JavaScript Code Example
```
// Get the current web
var web = new $REST.Web();

// Add a list
web.Lists().add({
    BaseTemplate: $REST.Types.ListTemplateType.GenericList,
    Description: "List used for development.",
    Title: "Dev"
})
    // Execute the request
    .execute();

// Get the list
var list = web.Lists("Dev");

// Add 10 items to the list
var items = [];
for(let i=0; i<10; i++) {
    // Create an item
    list.Items().add({ Title: "Dev " + (i+1) })
        /**
         * execute(callback, waitFl);
         * callback - Method executed after the request completes
         * waitFl - True to wait for the previous request to execute, otherwise it will execute immediately
         */
        // Execute the request
        .execute(function(item) {
            // Add this item to the array
            items.push(item);
        }, true);
}

// Wait for the requests to complete
web.done(function() {
    // Render the items
    this.renderItems(items);
});
```