[[Home|Home]]
### OData Queries
Each collection will have a generic "query" method with the input of the OData query operations. The oData object consists of the following properties:
* Custom - An optional string to be appended to the query string.
* Expand - A collection of strings representing the field names to expand.
* Filter - A string representing the filter to apply.
* GetAllItems - A flag to recursively get all items in a query.
* OrderBy - A collection of strings representing the fields to order by.
* QueryString - A read-only property representing the query string value of the oData object.
* Select - A collection of strings representing the field names to select.
* Skip - The number of objects to skip.
* Top - The maximum number of objects to return.

_Note - The "GetAllItems" flag will check the results for paging, and recursively get the results. This feature should **NOT** be used by default._

#### Query List Collection
```
// Get the current web's list collection
var list = (new $REST.List())
    // Query for the 'Dev' list
    .query({
        Filter: ["Title eq 'Dev'"]
    })
    // Execute the request
    .executeAndWait();
```

#### Query List Item Collection
```
// Get the 'Dev' list
(new $REST.List("Dev"))
    // Get the item collection
    .Items()
    // Query for my items, expanding the created by information
    .query({
        Select: ["Title", "Author/Id", "Author/Title"],
        Expand: ["Author"],
        Filter: "AuthorId eq 11"
    })
    // Execute the request
    .execute(function(items) {
        // Code goes here
    });
```

#### Query Large List (>5000 Items)
Refer to [[Querying Large Sets of Data|Querying-Large-Sets-of-Data]] for additional information on getting past the 5000 REST limit.
```
// Get the 'Dev' list
(new $REST.List("Dev"))
    // Get the item collection
    .Items()
    // Query for my items, expanding the created by information
    .query({
        Select: ["ID", "Title"],
        Top: 5000,
        GetAllItems: true
    })
    // Execute the request
    .execute(function(items) {
        // Code goes here
    });
```