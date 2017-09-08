[[Home|Home]]
## Example
```
JavaScript:
var $REST = require("gd-sprest");
var search = $REST.Search();

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.Search().getInfo();

TypeScript:
import {Search} from "gd-sprest";

let search = new Search();
```
## Input Parameters
* url: string
* [[targetInfo|Target-Information]]

## Methods

### query()
* [[settings|Search-Query]] 

### postquery()
* [[settings|Search-Query]] 

### suggest()
* [[settings|Search-Suggestion-Query]] 
