## Getting Started

### NPM
Add the npm package to your project:
```
npm --save install gd-sprest
```

### Bower
Add the package from bower:
```
bower install gd-sprest
```

### SharePoint
1. [Download]() the latest version of the JavaScript library.
2. Upload it to a SharePoint 2013/Online library.
3. Reference the script file.
  * Reference the script file using a webpart
  * Press F-12 and type in the following to the browser console window:
  ```
  var script = document.createElement("script");
  script.src = "/sites/dev/SiteAssets/gd-sprest.min.js";
  document.head.appendChild(script);
  ```