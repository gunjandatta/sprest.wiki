[[Home|Home]]
## Example
```
JavaScript:
var $REST = require("gd-sprest");
var site = $REST.Site();

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.Site().getInfo();

TypeScript:
import {Site} from "gd-sprest";

let site = new Site();
```

## Input Parameters
### url: string
### [[targetInfo|targetInfo]]


## Properties

* AllowDesigner: string
* AllowMasterPageEditing: string
* AllowRevertFromTemplate: string
* AllowSelfServiceUpgrade: string
* AllowSelfServiceUpgradeEvaluation: string
* CanUpgrade: string
* CompatibilityLevel: string
* EventReceiversIEventReceivers
* EventReceivers(id:string): IEventReceiver
* FeaturesIBase
* Id: string
* LockIssue: string
* MaxItemsPerThrottledOperation: string
* OwnerIUser
* PrimaryUri: string
* ReadOnly: string
* RecycleBin: string
* RootWebIWeb
* ServerRelativeUrl: string
* ShareByLinkEnabled: string
* ShowUrlStructure: string
* UiVersionConfigurationEnabled: string
* UpgradeInfo: string
* UpgradeReminderDate: string
* Upgrading: string
* Url: string
* Usage: string
* UserCustomActionsIUserCustomActions
* UserCustomActions(id:string): IUserCustomAction

## Methods
### createPreviewSPSite: IBase
* upgrade
* sendEmail

### extendUpgradeReminderDateIBase: IBase

### execute: ISite
* callback:function *Optional*

### execute: ISite
* waitFl: boolean

### execute: ISite
* callback: function
* waitFl: boolean

### executeAndWait: ISite;

### getCatalog: IBase
* typeCatalog

### getChanges: IBase
* query

### getCustomListTemplates: IBase
* web

### getWebTemplates: IBase
* LCID
* overrideCompatLevel

### invalidateIBase

### needsUpgradeByType: IBase
* versionUpgrade
* recursive

### openWeb: IWeb
* strUrl

### openWebById: IWeb
* gWebId

### runHealthCheck: IBase
* ruleId
* bRepair
* bRunAlways

### runUpgradeSiteSession: IBase
* versionUpgrade
* queueOnly
* sendEmail

### update: IBase
* data

### updateClientObjectModelUseRemoteAPIsPermissionSetting: IBase
* requireUseRemoteAPIs
