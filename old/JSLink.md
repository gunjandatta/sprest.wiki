[[Home|Home]]

The JSLink class is a helper for registering Client-Side Rendering (CSR) overrides. Refer to this [blog post](http://dattabase.com/js-links/) for more information on JSLinks and examples of this class object.

## Example
```
JavaScript:
var $REST = require("gd-sprest");
var jslink = new $REST.JSLink();

TypeScript:
import {JSLink} from "gd-sprest";

let jslink = new JSLink();
```

## Properties
* BaseViewID
* ListTemplateType
* OnPostRender
* OnPreRender
* Templates

## Methods
### getTemplate
Method to return the CSR template object.

### register
Method to register the CSR template override.