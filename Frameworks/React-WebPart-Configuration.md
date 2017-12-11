## [[Back|React-WebPart]]
This component is used with the [[WebPart|React WebPart]] component. This component renders a button to the page, displaying a configuration panel displaying the webpart's custom properties. This component can be extended for further customizations.

## Available Components
* _WebPartCfgPanel_
  * The base component rendering a button and panel
* _WebPartListCfg_
  * Allows the user to specify the target web and list
  * Inherits from the WebPartCfgPanel component
* _WebPartFieldCfg_
  * Allows the user to specify a list of fields from the selected list
  * Inherits from the WebPartListCfg component
* _WebPartSearchCfg_
  * Filters the list of fields to specific types allowed for the search webpart
  * Inherits from the WebPartFieldCfg component

### Additional Information
Reference this [blog post](http://dattabase.com/sharepoint-react-webparts/) for additional details of developing modern webparts in SharePoint 2013.