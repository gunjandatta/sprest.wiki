## [[Back|Home]]
### Request Execution
The library's base object contains an "execute" method. This method has been designed to provide intellisense to the requested object, and reduce the amount of code required to get and post data from SharePoint 2013/Online.

#### Intellisense
The execution method is designed to automatically determine the type interface, so the developer doesn't have to specify it. This is designed to work in JavaScript, NodeJS and TypeScript solutions. No additional libraries are required to be downloaded.
- [[JavaScript|Intellisense-JavaScript]]
- [[TypeScript|Intellisense-TypeScript]]

#### Execution Options
- execute(resolve:function)
- execute(waitFl:boolean)
- execute(resolve:function, waitFl:boolean)
    - Executes the request asynchronously
    - The resolve method is executed after the request execution is completed
- executeAndWait()
    - Executes the request synchronously
    - This is not recommended to use in production solutions, unless absolutely necessary.
    - This method was designed to be used to create scripts and to execute live requests in the browser console.

#### Request Execution Logic
[<img src="http://dattabase.com/wp-content/uploads/2016/11/executeMethod.png" alt="Execute Method" style="max-width:100%" />](http://dattabase.com/wp-content/uploads/2016/11/executeMethod.png)

#### Server-Side Like Experience
The execution method was designed to give a server-side like experience. Having a SharePoint development background going back to SharePoint 2007, server-side was basically the only way back then. This library will hopefully help SharePoint developers with wsp solution backgrounds an easy way into the new modern web stack.

##### Blog Series
Various blog posts have been created to help give an overview of the new modern web stack. The intro examples use the [Office Fabric-UI React](https://dev.office.com/fabric), so they can easily be expanded on.
- [[Office Fabric-UI React Intro|http://dattabase.com/sharepoint-app-fabric-ui-react-part-1-3/]]
- [[Office Fabric-UI React/Redux|http://dattabase.com/office-fabric-ui-reactredux-part-1-5/]]

##### Server-Side vs gd-sprest library
###### Server-Side Code Example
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

###### JavaScript Code Example
```
var $REST = require("gd-sprest");

// Get the current web
var web = $REST.Web();

// Add a list
web.Lists().add({
    BaseTemplate: $REST.SPTypes.ListTemplateType.GenericList,
    Description: "List used for development.",
    Title: "Dev"
}).execute();

// Get the list
// Note - We aren't executing a request here
var list = web.Lists("Dev");

// Add 10 items to the list
var items = [];
for(let i=0; i<10; i++) {
    // Create an item
    list.Items().add({ Title: "Dev " + (i+1) })
        // Execute the request
        // Note - We are setting the "waitFl" to true.
        // This will wait for the previous request to complete before executing.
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

###### TypeScript Code Example
```
import { SPTypes, Web } from "gd-sprest";

// Get the current web
var web = new Web();

// Add a list
web.Lists().add({
    BaseTemplate: SPTypes.ListTemplateType.GenericList,
    Description: "List used for development.",
    Title: "Dev"
}).execute();

// Get the list
// Note - We aren't executing a request here
var list = web.Lists("Dev");

// Add 10 items to the list
var items = [];
for(let i=0; i<10; i++) {
    // Create an item
    list.Items().add({ Title: "Dev " + (i+1) })
        // Execute the request
        // Note - We are setting the "waitFl" to true.
        // This will wait for the previous request to complete before executing.
        .execute(item => {
            // Add this item to the array
            items.push(item);
        }, true);
}

// Wait for the requests to complete
web.done(() => {
    // Render the items
    this.renderItems(items);
});
```