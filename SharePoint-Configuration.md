[[Helper Methods|Helper-Class]]
## SharePoint Configuration Class
Refer to this [blog post](http://dattabase.com/sharepoint-scripts-starter-project/) for examples of using this class.

### Example
```
JavaScript:
var spCfg = new $REST.Helper.SPConfig({
  ListCfg: [
    {
       // List Configuration Goes Here
    }
  ]
});

NodeJS:
import {SPConfig} from "gd-sprest";

let spCfg = new SPConfig({
  ListCfg: [
    {
       // List Configuration Goes Here
    }
  ]
});
```

### Constructor
* configuration:ISPConfigProps
* webUrl?:string

### Methods
#### install
* callback?: any

This method will create the objects defined in the configuration file. The order of creation is:
1. Fields
2. Content Types (To Be Developed)
3. Lists
4. User Custom Actions

#### installByType
* cfgType: number
* callback?: any
* targetName?: string

#### installContentType
* ctName: string
* callback?: any

#### installList
* listName: string
* callback?: any

#### installSiteCustomAction
* caName: string
* callback?: any

#### installWebCustomAction
* caName: string
* callback?: any

#### uninstall
* callback?: any

This method will remove the objects defined in the configuration file. The order of removal is:
1. User Custom Actions
2. Lists
3. Content Types (To Be Developed)
4. Fields

#### uninstallByType
* cfgType: number
* callback?: any
* targetName?: string

#### uninstallContentType
* ctName: string
* callback?: any

#### uninstallList
* listName: string
* callback?: any

#### uninstallSiteCustomAction
* caName: string
* callback?: any

#### uninstallWebCustomAction
* caName: string
* callback?: any

### SharePoint Configuration Properties
#### CustomActionCfg
A collection of custom action configurations.

#### FieldCfg
A collection of field configurations.

#### ListCfg
A collection of list configurations.

### SharePoint Configuration Types
0 - Fields

1 - Content Types

2 - Lists

3 - Site User Custom Actions

4 - Web User Custom Actions