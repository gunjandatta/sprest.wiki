## [[Back|Navigation]]
## Browser Console
#### Get the navigation
```
var menu = $REST.Navigation().MenuState().executeAndWait();
```
#### Get a navigation node
```
var menu = $REST.Navigation(1033).MenuState().executeAndWait();
```
#### Get the navigation specifying parameters
```
var menu = $REST.Navigation().getMenuState(1025, 5).executeAndWait();
```
## JavaScript
#### Reference the library
```
var $REST = require("gd-sprest");
```
#### Get the navigation
```
// Get the navigation
$REST.Navigation()
    // Get the menu state
    .MenuState()
    // Execute the request
    .execute(function(menu) {
        // Parse the menu nodes
        var nodes = menu.Nodes.results;
        for(var i=0; i<nodes.length; i++) {
            var node = nodes[i];

            // Code goes here
        });
    });
```
#### Get a navigation node
```
// Get the navigation
$REST.Navigation()
    // Get the menu state
    .MenuState(1033)
    // Execute the request
    .execute(function(menu) {
        // Parse the menu nodes
        var nodes = menu.Nodes.results;
        for(var i=0; i<nodes.length; i++) {
            var node = nodes[i];

            // Code goes here
        });
    });
```
## TypeScript
#### Reference the library
```
import { Navigation } from "gd-sprest";
```
#### Get the navigation
```
// Get the navigation
(new Navigation())
    // Get the menu state
    .MenuState()
    // Execute the request
    .execute(menu => {
        // Parse the menu nodes
        let nodes = menu.Nodes.results;
        for(let i=0; i<nodes.length; i++) {
            let node = nodes[i];

            // Code goes here
        });
    });
```
#### Get a navigation node
```
// Get the navigation
(new Navigation())
    // Get the menu state
    .MenuState(1033)
    // Execute the request
    .execute(menu => {
        // Parse the menu nodes
        let nodes = menu.Nodes.results;
        for(let i=0; i<nodes.length; i++) {
            let node = nodes[i];

            // Code goes here
        });
    });
```