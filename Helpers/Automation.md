## [[Back|Home]]
Refer to this [blog post](http://dattabase.com/sharepoint-scripts-starter-project/) for examples of using this class.

### Demo
![Automation](https://github.com/gunjandatta/sprest/wiki/images/demo-SPConfig.gif)

### Fields
Refer to [[this page|Automation-Fields]] for code examples of the "CustomFields" property.

### Code Example
#### JavaScript
```
var $REST = require("gd-sprest");

// Create the configuration
var spCfg = new $REST.Helper.SPConfig({
    // Custom site fields
    CustomFields: [
        // Field Information
    ],
    // Custom lists
    ListCfg: [
        {
            CustomFields: [
                // Field Information
            ],
            ListInformation: {
                BaseTemplate: $REST.SPTypes.ListTemplateType.GenericList,
                Title: "My Custom List"
            },
            ViewInformation: [
                {
                    // View Information
                }
            ]
        }
    ]
});

// Install the configuration
spCfg.install();

// Uninstall the configuration
spCfg.uninstall();
```
#### TypeScript
```
import { Helper } from "gd-sprest";

// Create the configuration
let spCfg = new Helper.SPConfig({
    // Custom site fields
    CustomFields: [
        // Field Information
    ],
    // Custom lists
    ListCfg: [
        {
            CustomFields: [
                // Field Information
            ],
            ListInformation: {
                BaseTemplate: $REST.SPTypes.ListTemplateType.GenericList,
                Title: "My Custom List"
            },
            ViewInformation: [
                {
                    // View Information
                }
            ]
        }
    ]
});

// Install the configuration
spCfg.install();

// Uninstall the configuration
spCfg.uninstall();
```

### Class Overview
#### Constructor
* configuration:ISPConfigProps
* webUrl?:string

#### Methods
###### install
* callback?: any

This method will create the objects defined in the configuration file. The order of creation is:
1. Fields
2. Content Types
3. Lists
4. User Custom Actions
5. Web Parts

###### installByType
* cfgType: number
* callback?: any
* targetName?: string

###### installList
* listName: string
* callback?: any

###### installSiteCustomAction
* caName: string
* callback?: any

###### installWebCustomAction
* caName: string
* callback?: any

###### uninstall
* callback?: any

This method will remove the objects defined in the configuration file. The order of removal is:
1. Web Parts
2. User Custom Actions
3. Lists
4. Content Types
5. Fields

###### uninstallByType
* cfgType: number
* callback?: any
* targetName?: string

###### uninstallList
* listName: string
* callback?: any

###### uninstallSiteCustomAction
* caName: string
* callback?: any

###### uninstallWebCustomAction
* caName: string
* callback?: any

#### SharePoint Configuration Properties
* ContentTypes - A collection of content type configurations.
* CustomActionCfg - A collection of custom action configurations.
* Fields - A collection of field configurations.
* ListCfg - A collection of list configurations.
* SharePoint Configuration Types
  0. Fields
  1. Content Types
  2. Lists
  3. Site User Custom Actions
  4. Web User Custom Actions
  5. Web Parts