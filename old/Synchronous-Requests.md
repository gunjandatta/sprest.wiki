[[Home|Home]]

The **executeAndWait** method executes the request synchronously.

## Examples
```
// Get a list
var list = $REST.List("Documents").executeAndWait();
```
![List Example](https://raw.githubusercontent.com/gunjandatta/sprest/master/images/powershell-getList.png)

```
// Get the current site
var site = $REST.Site().executeAndWait();
```
![List Example](https://raw.githubusercontent.com/gunjandatta/sprest/master/images/powershell-getSite.png)

```
// Get the current web
var web = $REST.Web().executeAndWait();
```
![Web Example](https://raw.githubusercontent.com/gunjandatta/sprest/master/images/powershell-getWeb.png)