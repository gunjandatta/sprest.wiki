## [[Back|Home]]
The ability to store data in local or session storage is useful for performance. Below are examples on how to cache the objects.

### JavaScript Code Example
```
var $REST = require("gd-sprest");

// Method to load the data
function(load) {
    // Return a promise
    return new Promise(function(resolve, reject) {
        // See if the data has been loaded
        var data = localStorage.getItem("MyListItems");
        if(data) {
            // Parse the data
            var items = $REST.Helper.parse(data);
            if(items) {
                // Resolve the request
                resolve(items.results);
            }
        }

        // Get the target list by its name
        $REST.List("My List")
            // Get the items
            .Items()
            // Set the query
            .query({
                OrderBy: ["Category", "Title"]
            })
            // Execute the request
            .execute(function(items) {
                // Store the items in the local storage
                localStorage.setItem("MyListItems", items.stringify());

                // Resolve the results
                resolve(items.results);
            });
    });
}
```
### TypeScript Code Example
```
import { Helper, List } from "gd-sprest";

// Method to load the data
load = () => {
    // Return a promise
    return new Promise((resolve, reject) => {
        // See if the data has been loaded
        let data = localStorage.getItem("MyListItems");
        if(data) {
            // Parse the data
            let items = Helper.parse(data);
            if(items) {
                // Resolve the request
                resolve(items.results);
            }
        }


        // Get the target list by its name
        (new List("My List"))
            // Get the items
            .Items()
            // Set the query
            .query({
                OrderBy: ["Category", "Title"]
            })
            // Execute the request
            .execute(items => {
                // Store the items in the local storage
                localStorage.setItem("MyListItems", items.stringify());

                // Resolve the results
                resolve(items.results);
            });
    });
}
```