## [[Back|React-WebPart]]
### IWebPartCfg - WebPart Configuration
* WebPartId:string
    * The webpart id containing the element

### IWebPartCfgProps - WebPart Configuration Properties
* cfg:IWebPartCfg
    * The webpart configuration
* cfgElementId:string
    * The target element id to render the component to

### IWebPartCfgState - WebPart Configuration State
* cfg:IWebPartCfg
    * The webpart configuration

### IWebPartCfgPanel - WebPart Configuration Panel
* _errorMessage:HTMLDivElement
    * A reference to the error message element.
* _panel:Panel
    * A reference to the configuration panel element.
* onRenderContents:(cfg:IWebPartCfg) => JSX.Element | Array<JSX.Element>
    * The render contents event.
* onRenderFooter:() => JSX.Element | Array<JSX.Element>
    * The render footer event.
* onRenderHeader:() => JSX.Element | Array<JSX.Element>
    * The render header event.
* saveConfiguration:(wpCfg:IWebPartCfg) => void
    * Method to save the webpart configuration.
    * This method will cause a postback, since it updates the webpart content.