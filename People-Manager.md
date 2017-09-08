[[Home|Home]]
## Example
```
JavaScript:
var $REST = require("gd-sprest");
var peopleManager = new $REST.PeopleManager();

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.PeopleManager().getInfo();

TypeScript:
import {PeopleManager} from "gd-sprest";

let peopleManager = new PeopleManager();
```
## Input Parameters
* [[targetInfo|Target-Information]]

## Methods

### amIFollowedBy
* accountName:string

### amIFollowing
* accountName:string

### follow
* accountName:string

### followTag
* id:string

### getFollowedTags
* maxCount:number

### getFollowersFor
* accountName:string

### getMyFollowers

### getMyProperties

### getMySuggestions

### getPeopleFollowedBy
* accountName:string

### getPeopleFollowedByMe

### getPropertiesFor
* accountName:string

### getTrendingTags

### getUserProfilePropertyFor
* accountName:string
* propertyName:string

### hideSuggestion
* accountName:string

### isFollowing
* possibleFollowerAccountName:string
* possibleFolloweeAccountName:string

### setMyProfilePicture
* stream:any

### stopFollowing
* accountName:string

### stopFollowingTag
* id:string

