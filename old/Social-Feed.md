[[Home|Home]]
## Example
```
JavaScript:
var $REST = require("gd-sprest");
var myNews = $REST.SocialFeed.myNews();

NodeJS:
var $REST = require("gd-sprest");
var request = $REST.SocialFeed.myNews().getInfo();

TypeScript
import {SocialFeed} from "gd-sprest";

let myNews = (new SocialFeed()).myNews();
```
## Methods

### actor
* accountName:string

### actorFeed
* accountName:string

### clearMyUnreadMentionCount

### my

### myFeed

### myLikes

### myMentionFeed

### myNews

### myTimelineFeed

### myUnreadMentionCount

### postToFeed
* creationData:SocialPostCreationData

### postToMyFeed
* accountName:string
* creationData:SocialPostCreationData

