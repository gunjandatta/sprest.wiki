[[Home|Home]]

The context information is a reference to the _spPageContextInfo global variable.

## Example
```
JavaScript:
$REST.ContextInfo

NodeJS:
import {ContextInfo} from "gd-sprest";
```
## Methods
* getWeb - Method to get the context information for a web.
### Example
```
JavaScript:
$REST.ContextInfo.getWeb("/")

NodeJS:
import {ContextInfo} from "gd-sprest";

ContextInfo.getWeb("/")
```

## Properties
The property values come from the _spPageContextInfo global variable.
* alertsEnabled
* allowSilverlightPrompt
* clientServerTimeDelta
* crossDomainPhotosEnabled
* currentCultureName
* currentLanguage
* currentUICultureName
* env
* existsFl
* hasManageWebPermisions
* isAnonymousGuestUser
* isAppWeb
* isSiteAdmin
* layoutsUrl
* pageItemId
* pageListId
* pagePersonalizationScope
* profileUrl
* serverRequestPath
* siteAbsoluteUrl
* siteClientTag
* siteServerRelativeUrl
* systemUserKey
* tenantAppVersion
* themeCacheToken
* updateFromDigestPageLoaded
* userId
* userLoginName
* webAbsoluteUrl
* webLanguage
* webLogoUrl
* webPermMask
* webServerRelativeUrl
* webTemplate
* webTitle
* webUIVersion