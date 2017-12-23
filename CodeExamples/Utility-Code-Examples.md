## [[Back|Web]]
## Browser Console
#### Send an email
```
$REST.Utility().sendEmail({ To: "user@sharepoint.com", Subject: "Test Email", Body: "<p>The email content</p>" }).executeAndWait();
```
## JavaScript
#### Reference the library
```
var $REST = require("gd-sprest");
```
#### Send an email
```
// Send the email
(new Utility()).sendEmail({
    To: "user@sharepoint.com",
    Subject: "Test Email",
    Body: "<p>The email content"</p>"
}).execute(function() => {
    // Email was sent
});
```
## TypeScript
#### Reference the library
```
import { Utility } from "gd-sprest";
```
#### Send an email
```
// Send the email
(new Utility()).sendEmail({
    To: "user@sharepoint.com",
    Subject: "Test Email",
    Body: "<p>The email content"</p>"
}).execute(() => {
    // Email was sent
});
```