## [[Back|Home]]
One of the more important features of this framework is the intellisense. The classes have been setup to ensure the developer does not need to define the output type of the request. The "Types" and "SPTypes" classes can both be imported into the project. The "Types" class includes allows of the interfaces available in the library. The "SPTypes" class contains all of the enumerators in SharePoint. These interfaces can be used to provide intellisense for the custom variables.

### Demo
The demo below executes a query against the "Site Assets" library in the current web. It uses the OData query to return the list fields and items. The "list" object in the execute function displays the "Fields" intellisense to be a variable. Next the demo removes the OData query, changing the request to only query for the list object. The "Fields" property then changes to being a method, based on the changes to the request.

![Intellisense](https://github.com/gunjandatta/sprest/wiki/images/demo-Intellisense.gif)