[[Home|Home]]
## Example
```
JavaScript:
var $REST = require("gd-sprest");
var web = $REST.Web();

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.Web().getInfo();

TypeScript:
import {Web} from "gd-sprest";

let web = new Web();
```

## Input Parameters
### url: string
### [[targetInfo|Target-Information]]


## Properties

* AllowCreateDeclarativeWorkflowForCurrentUser
* AllowDesignerForCurrentUser
* AllowMasterPageEditingForCurrentUser
* AllowRevertFromTemplateForCurrentUser
* AllowRssFeeds
* AllowSaveDeclarativeWorkflowAsTemplateForCurrentUser
* AllowSavePublishDeclarativeWorkflowForCurrentUser
* AllProperties
* AppInstanceId
* AssociatedMemberGroup(): IGroup;
* AssociatedOwnerGroup(): IGroup;
* AssociatedVisitorGroup(): IGroup;
* AvailableContentTypes
* AvailableFields
* Configuration
* ContentTypes(): IContentTypes;
* ContentTypes(id:string): IContentType;
* Created
* CurrentUser(): IUser;
* CustomMasterUrl
* Description
* DesignerDownloadUrlForCurrentUser
* DocumentLibraryCalloutOfficeWebAppPreviewersDisabled
* EffectiveBasePermissions()
* EnableMinimalDownload
* EventReceivers(): IEventReceivers;
* EventReceivers(id:string): IEventReceiver;
* Features
* Fields(): IFields;
* Fields(internalNameOrTitle:string): IField;
* Folders(): IFolders;
* Folders(url:string): IFolder;
* Id
* Language
* LastItemModifiedDate
* Lists(): ILists;
* Lists(name:string): IList;
* ListTemplates
* ListTemplates(name:string): any;
* MasterUrl
* Navigation
* ParentWeb
* PushNotificationSubscribers
* QuickLaunchEnabled
* RecycleBin
* RecycleBinEnabled
* RegionalSettings
* RoleDefinitions(): IRoleDefinitions;
* RoleDefinitions(name:string): IRoleDefinition;
* RootFolder(): IFolder;
* RootFolder(url:string): IFile;
* SaveSiteAsTemplateEnabled
* ServerRelativeUrl
* ShowUrlStructureForCurrentUser
* SiteGroups(): ISiteGroups;
* SiteGroups(name:string): IGroup;
* SiteUserInfoList
* SiteUsers(): IUsers;
* SiteUsers(id): IUser;
* SupportedUILanguageIds
* SyndicationEnabled
* ThemeInfo
* Title
* TreeViewEnabled
* UIVersion
* UIVersionConfigurationEnabled
* Url
* UserCustomActions(): IUserCustomActions;
* UserCustomActions(id:string): IUserCustomAction;
* WebInfos
* Webs(): IWebs;
* WebTemplate
* WorkflowAssociations
* WorkflowTemplates

## Methods

### applyTheme(): IBase
* colorpaletteurl: string
* fontschemeurl: string
* backgroundimageurl: string
* sharegenerated: boolean

### applyWebTemplate
* name: string

### breakRoleInheritance
* copyRoleAssignments
* clearSubScopes

### delete

### doesPushNotificationSubscriberExist
* id

### doesUserHavePermissions
* high
* low

### ensureUser
* logonName

### execute: IWeb
* callback:function *Optional*

### execute: IWeb
* waitFl: boolean

### execute: IWeb
* callback: function
* waitFl: boolean

### executeAndWait: IWeb;

### executeRemoteLOB
* inputStream

### getAppBdcCatalog

### getAppBdcCatalogForAppInstance
* id

### getAppInstanceById
* id

### getAppInstancesByProductId
* id
### getAvailableWebTemplates
* lcid
* doIncludeCrossLanguage

### getCatalog
* galleryType

### getChanges
* query

### getContextWebInformation

### getCustomListTemplates

### getDocumentLibraries
* url

### getEntity
* namespace
* name

### getFileByServerRelativeUrl: IFile
* url

### getFolderByServerRelativeUrl: IFolder
* url

### getList: IList
* url

### getPushNotificationSubscriber
* id

### getPushNotificationSubscribersByArgs
* args

### getPushNotificationSubscribersByUser
* loginName

### getSubwebsFilteredForCurrentUser
* nWebTemplateFilter
* nConfigurationFilter

### getUserById: IUser
* id

### getUserEffectivePermissions
* loginName

### getWebUrlFromPageUrl
* url

### loadAndInstallApp
* appPackageStream

### loadAndInstallAppInSpecifiedLocale
* appPackageStream
* installationLocaleLCID

### loadApp
* appPackageStream
* installationLocaleLCID

### mapToIcon
* filename
* progid
* size

### processExternalNotification
* stream

### registerPushNotificationSubscriber
* deviceAppInstanceId
* serviceToken

### resetRoleInheritance

### unregisterPushNotificationSubscriber
* id

### update
* data: object
