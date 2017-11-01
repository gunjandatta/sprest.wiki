Reference this [blog post](http://dattabase.com/sharepoint-react-webparts/) for additional details of developing modern webparts in SharePoint 2013.

The webpart component allows the developer to easily assign a component to be rendered based on the page's current state (Display/Edit). The component supports the following page types:
* Publishing Pages
* WebPart Pages
* Wiki Pages

### Properties
* cfgElementId - The webpart configuration target element id.
* displayElement - The react component to display in "Display" mode.
* editElement - The react component to display in "Edit" mode.
* helpTitle - The help title link name.
* helpUrl - The help title link url.
* onPostRender - Event executed after the webpart is rendered.
* onRenderDisplayElement - Event used in-place of defining the "displayElement" property.
* onRenderEditElement - Event used in-place of defining the "editElement" property.
* targetElementId - The webpart target element id.

### Fabric Component
The [Fabric Component](https://github.com/OfficeDev/office-ui-fabric-react/wiki/The-Fabric-Component) should be used to wrap the Fabric UI react components. By default the WebPart will wrap the display and edit elements in a <Fabric>{element}</Fabric> component, so there is no need to add this to you application.

### Code Example
```
import { WebPart, WebPartTabs } from "gd-sprest-react";

export class Tabs {
    constructor() {
        // Create an instance of the webpart
        new WebPart({
            displayElement: WebPartTabs,
            targetElementId: "wp-tabs"
        });
    }
}
```

### Available WebParts
#### List
This webpart allows the developer to define a CAML or OData query, which then triggers the following events:
* onRenderContainer - An optional event to control how the webpart is rendered. The input property of this event are the list items.
* onRenderItem - The required event to return the item component. The input property of this event is the list item.

_Reference this [github project](https://github.com/gunjandatta/sprest-webparts/tree/master/src/list) for an example of using the List webpart._

#### Search
This webpart generates a mapper for filtering the list data, based on the item data. The searchable fields are defined in the webpart's configuration.

_Reference this [github project](https://github.com/gunjandatta/sprest-webparts/tree/master/src/docView) for an example of using the Search webpart._

#### Tabs
This webpart displays the associated webparts within its zone in tabs.

_Reference this [github project](https://github.com/gunjandatta/sprest-webparts/tree/master/src/tabs) for an example of using the Tabs webpart._