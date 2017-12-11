## [[Back|React-WebPart]]
### WebPart Properties
* cfgElementId:string
    * The target element id to render the edit element to
* displayElement:React.ComponentClass<any>
    * The display element
* editElement:React.ComponentClass<any>
    * The edit element
* helpTitle:string
    * The help link title
* helpUrl:string
    * The help link url
* onPostRender:(targetInfo:IWebPartTargetInfo) => void
    * Event triggered after the element renders
* onRenderDisplayElement:(targetInfo: IWebPartTargetInfo) => any
    * The display element event
    * Use this in place of the displayElement property
* onRenderEditElement:(targetInfo: IWebPartTargetInfo) => any
    * The edit element event
    * Use this in place of the editElement property
* targetElementId:string
    * The target element id to render the display element to

### [Code Example](https://github.com/gunjandatta/sprest-webparts)
#### JavaScript
```
var $REST = require("gd-sprest-react");
import { WebPart, WebPartTabs } from "gd-sprest-react";
import { Configuration } from "./cfg";

/**
 * Tabs
 */
export class Tabs {
    // Configuration
    static Configuration = Configuration;

    /**
     * Constructor
     */
    constructor() {
        // Create an instance of the webpart
        new WebPart({
            displayElement: WebPartTabs,
            targetElementId: "wp-tabs",
        });
    }
}
```

#### TypeScript
```
import { WebPart, WebPartTabs } from "gd-sprest-react";
import { Configuration } from "./cfg";

/**
 * Tabs
 */
export class Tabs {
    // Configuration
    static Configuration = Configuration;

    /**
     * Constructor
     */
    constructor() {
        // Create an instance of the webpart
        new WebPart({
            displayElement: WebPartTabs,
            targetElementId: "wp-tabs",
        });
    }
}
```