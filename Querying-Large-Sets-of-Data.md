[[Home|Home]]
### REST Limitations
The number of results returned from REST defaults to 100 and returns a maximum of 5000.

### The Hidden "__next" Property
SharePoint will return a "__next" property containing the url to the next batch of results, if it exists.

#### How to Get All the Results
The framework will not recursively get all items by default. This feature is ONLY available when using the "query" OData method for asynchronous requests, as shown in the code example below. Refer to the [example project](https://github.com/gunjandatta/sprest-large-list) for additional details.
```
// Get the list
(new $REST.List("Dev"))
    // Get the list items
    .Items()
    // Query for the top 5000 items
    .query({ Top: 5000, GetAllItems: true })
    // Execute the request
    .execute(function (items) {
            // Code goes here...
    });
```

#### How to Get Next Set of Results
If you do not use the OData query, the framework will include a "next()" method if the "__next" property is present. Executing this method will retrieve the next set of results.

##### Get the List Items
```
// Get the list
var items = (new $REST.List("Dev"))
    // Get the list items
    .Items()
    // Execute and wait for the request to complete
    .executeAndWait();
```
![Get the Items](http://dattabase.com/wp-content/uploads/2016/12/getItems.png)

##### Get the Next Set of Results
```
// Get the next set of items
var nextSet = items.next().executeAndWait();
```
![Get the Next Set of Results](http://dattabase.com/wp-content/uploads/2016/12/getNextSetOfResults.png)
