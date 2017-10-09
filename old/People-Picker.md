[[Home|Home]]

## Example
```
JavaScript:
var $REST = require("gd-sprest");
var peoplePicker = new $REST.PeoplePicker();

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.PeoplePicker().getInfo();

TypeScript:
import {PeoplePicker} from "gd-sprest";

let peoplePicker = new PeoplePicker();
```

## Methods
### clientPeoplePickerResolveUser: IPeoplePickerResolveUser
* queryParams:PeoplePickerQuery

### clientPeoplePickerSearchUser: IPeoplePickerSearchUser
* queryParams:PeoplePickerQuery

