[[Home|Home]]
## Example
```
JavaScript:
var $REST = require("gd-sprest");
var userProfile = new $REST.UserProfile();

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.UserProfile().getInfo();

TypeScript:
import {UserProfile} from "gd-sprest";

let userProfile = new UserProfile();
```
## Input Parameters
* [[targetInfo|Target-Information]]

## Methods

### createPersonalSiteEnqueueBulk
* interactiveFl:boolean

### shareAllSocialData
* publicFl:boolean
