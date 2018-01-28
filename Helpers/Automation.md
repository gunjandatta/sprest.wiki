## [[Back|Home]]
### SharePoint Configuration
The "SharePoint Configuration" class allows the developer to define configuration files for the SharePoint solution. The configuration options are available through the built-in intellisense, shown below. This configuration class contains built-in methods to install and uninstall the SharePoint assets. Refer to the [[code examples|SPConfig]] for examples of using this class.
![SharePoint Enumerator Types](https://github.com/gunjandatta/sprest/wiki/images/intellisense-ts-types-cfg-type.png)

#### Demo
![Automation](https://github.com/gunjandatta/sprest/wiki/images/demo-SPConfig.gif)

#### [[Fields|Automation-Fields]]
The intellisense has been designed to handle advanced field customizations.

### Class Overview
#### Constructor
* configuration:ISPConfigProps
* webUrl?:string

#### Methods
##### install
* callback?: any

This method will create the objects defined in the configuration file. The order of creation is:
1. Fields
2. Content Types
3. Lists
4. User Custom Actions
5. Web Parts

##### uninstall
* callback?: any

This method will remove the objects defined in the configuration file. The order of removal is:
1. Web Parts
2. User Custom Actions
3. Lists
4. Content Types
5. Fields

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