[[Home|SP-REST-Framework]]

The **executeAndWait** method executes the request synchronously.

## Examples
```
// Get a list
var list = (new $REST.List("Documents")).executeAndWait();
```
![List Example](https://raw.githubusercontent.com/gunjandatta/sprest/master/images/powershell-getList.png)

```
// Get the current site
var site = (new $REST.Site()).executeAndWait();
```
![List Example](https://raw.githubusercontent.com/gunjandatta/sprest/master/images/powershell-getSite.png)

```
// Get the current web
var web = (new $REST.Web()).executeAndWait();
```
![Web Example](https://raw.githubusercontent.com/gunjandatta/sprest/master/images/powershell-getWeb.png)