## Getting Started - Browser

### Reference the Script
The library will need to be referenced. The latest version of the library can be [downloaded here](https://raw.githubusercontent.com/gunjandatta/sprest/master/dist/gd-sprest.min.js). Once uploaded to a SharePoint library, the script file can be referenced in various ways:

*_SharePoint Designer_*
Using SharePoint designer, add a script tag referencing the file:
```
<script type="text/javascript" src="/sites/dev/SiteAssets/gd-sprest.min.js"></script>
```

*_WebPart_*
Edit a webpart or wiki page, and add a Script Editor webpart to the page. Once added, edit the source and add a script tag reference to the webpart:
```
<script type="text/javascript" src="/sites/dev/SiteAssets/gd-sprest.min.js"></script>
```

*_Manual_*
To manually reference the script file, press F-12 to access the browser development tools and access the browser console. Type in the following to reference the script file.
```
var script = document.createElement("script");
script.src = "/sites/dev/SiteAssets/gd-sprest.min.js";
document.head.appendChild(script);
```

### $REST Global Variable
The gd-sprest library will add a $REST global varible to the DOM. The $REST variable constains the following:

-- ContextInfo - The _spPageContextInfo variable reference.
-- DefaultRequestToHostFl _(False by default)_ - Flag to target the current or host web for requests.
_Note - This is for the app web._
-- Email - Reference to the _/\_api/SP.Utilities.Utility.SendEmail_ api.
-- Helper - Helper classes.
-- JSLink - Used for JSLink development.
-- List - Shortcut to reference the _/\_api/web/lists/getByTitle('[List Name]')_ api.
-- PeopleManager - Reference to the _/\_api/SP.UserProfiles.PeopleManage_ api.
-- PeoplePicker - Reference to the _/\_api/SP.UI.ApplicationPages.ClientPeoplePickerWebServiceInterface_ api.
-- ProfileLoader - Reference to the _/\_api/SP.UserProfiles.ProfileLoader.GetProfileLoader_ api.
-- Search - Reference to the _/\_api/search_ api.
-- Site - Reference to the _/\_api/site_ api.
-- SocialFeed - Reference to the _/\_api/social.feed_ api.
-- UserProfile - Shortcut to reference the _/\_api/SP.UserProfiles.ProfileLoader.getProfileLoader/getUserProfile_ api.
-- Web - Reference to the _/\_api/web_ api.

### PowerShell-Like Experience
The library allows the developer to execute both synchronous and asynchronous requests. To be clear, *asynchronous requests* are always recommended over synchronous requests. Using synchronous requests in the browser's console window can give a powershell like experience.

#### Code Example
```
var webInfo = $REST.Web().query({ Expand: ["Lists", "Fields", "RootFolder"] }).executeAndWait();
```

#### Demo
![PowerShell](https://raw.githubusercontent.com/gunjandatta/sprest/master/images/demo-ConsoleWindow.gif)