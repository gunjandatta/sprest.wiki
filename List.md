[[Home|Home]]
## Example
```
JavaScript:
var $REST = require("gd-sprest");

// Get by the display name
var list = $REST.List("[List Name]");

// Get by the entity type name
var list = $REST.List.getByEntityName("[List Entity Type Name]");

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.List("[List Name]").getInfo();

TypeScript:
import {List} from "gd-sprest";

// Get by the display name
let list = new List("[List Name]");

// Get by the entity type name
let list = List.getByEntityName("[List Entity Type Name]");
```

## Input Parameters
### listName: string
### [[targetInfo|targetInfo]]

## Properties
* AllowContentTypes
* BaseTemplate
* BaseType
* BrowserFileHandling()
* ContentTypes(): IContentTypes
* ContentTypes(id:string): IContentType
* ContentTypesEnabled
* Created
* DataSource()
* DefaultContentApprovalWorkflowId
* DefaultDisplayFormUrl()
* DefaultEditFormUrl()
* DefaultNewFormUrl()
* DefaultView(): IView
* DefaultViewUrl()
* Description
* Direction
* DocumentTemplateUrl
* DraftVersionVisibility
* EffectiveBasePermissions: IBase
* EffectiveBasePermissionsForUI: IBase
* EnableAttachments
* EnableFolderCreation
* EnableMinorVersions
* EnableModeration
* EnableVersioning
* EntityTypeName
* EventReceivers(): IEventReceivers
* EventReceivers(id:string): IEventReceiver
* Fields(): IFields
* Fields(internalNameOrTitle:string): IField
* FirstUniqueAncestorSecurableObject()
* ForceCheckout
* Forms: IBase
* Forms(id:string): IBase
* HasExternalDataSource
* HasUniqueRoleAssignments: IBase
* Hidden
* Id
* ImageUrl
* InformationRightsManagementSettings: IBase
* IrmEnabled
* IrmExpire
* IrmReject
* IsApplicationList
* IsCatalog
* IsPrivate
* IsSiteAssetsLibrary()
* ItemCount
* Items(): IListItems
* Items(id:number): IListItem
* LastItemDeletedDate
* LastItemModifiedDate
* ListItemEntityTypeFullName
* MultipleDataList
* NoCrawl
* OnQuickLaunch()
* ParentWeb: IBase
* ParentWebUrl
* RoleAssignments(): IRoleAssignments
* RoleAssignments(id:string): IRoleAssignment
* RootFolder(): IFolder
* RootFolder(url:string): IFile
* SchemaXml()
* ServerTemplateCanCreateFolders
* TemplateFeatureId
* Title
* UserCustomActions(): IUserCustomActions
* UserCustomActions(id:string): IUserCustomAction
* ValidationFormula()
* ValidationMessage()
* Views(): IViews
* Views(id:string): IView
* WorkflowAssociations()

## Methods

### breakRoleInheritance(copyRoleAssignments, clearSubScopes)

### delete: IBase

### execute: IList
* callback?:(...args) => any

### execute: IList
* waitFl:boolean

### execute: IList
* callback:any
* waitFl:boolean

### executeAndWait(): IList


### (Static Method) getByEntityName(): IList
If the callback is define the request will execute asynchronously, otherwise it will execute synchronously and return the list object.
* enitytTypeName:string
* callback?:(IList) => void
* targetInfo?: ITargetInfo

### getChanges: IBase
* query

### getItemById: IListItem
* id

### getItems: IListItems
* viewXml

### getItemsByQuery: IListItems
* camlQuery

### getListItemChangesSinceToken: IBase
* query

### getRelatedFields: IBase

### getUserEffectivePermissions: IBase
* loginName

### getViewById: IView
* viewId

### recycle: IBase

### renderListData: IBase
* viewXml

### renderListFormData: IBase
* itemId
* formId
* mode:Types.ControlMode


### reserveListItemId: IBase

### resetRoleInheritance: IBase

### update: IBase
* data: object
