## [[Back|Utility]]
## Browser Console
#### Send an email
```
$REST.Utility().sendEmail({ To: "user@sharepoint.com", Subject: "Test Email", Body: "<p>The email content</p>" }).executeAndWait();
```
#### Resolve a principal
```
$REST.Utility().resolvePrincipal({ input: "user@sharepoint.com", scopes: 15, sources: 15 }).executeAndWait();
```
#### Search principals
```
$REST.Utility().searchPrincipals({ input: "user", maxCount: 50 }).executeAndWait();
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
#### Resolve a principal user
```
// Resolve a principal user
(new Utility()).resolvePrincipal({
    input: "user@sharepoint.com",
    scopes: $REST.SPTypes.PrincipalTypes.All,
    sources: $REST.SPTypes.PrincipalSources.All
}).execute(function(response) {
    var user = response.ResolvePrincipalInCurrentContext;

    // Code goes here
});
```
#### Search principals
```
// Search the principals
(new Utility()).searchPrincipals({
    input: "user@sharepoint.com",
    maxCount: 50
}).execute(function(response) {
    var users = response.results;

    // Code goes here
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
#### Resolve a principal user
```
// Resolve a principal user
(new Utility()).resolvePrincipal({
    input: "user@sharepoint.com",
    scopes: $REST.SPTypes.PrincipalTypes.All,
    sources: $REST.SPTypes.PrincipalSources.All
}).execute(response => {
    let user = response.ResolvePrincipalInCurrentContext;

    // Code goes here
});
```
#### Search principals
```
// Search the principals
(new Utility()).searchPrincipals({
    input: "user@sharepoint.com",
    maxCount: 50
}).execute(response => {
    let users = response.results;

    // Code goes here
});