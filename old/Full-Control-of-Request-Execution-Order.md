[[Home|home]]

The requests executed against the server, in general, are done asynchronously. This forces developers to write additional code to handle dependent calls. The "executeMethod()" has an optional "waitFl" flag input parameter. This flag allows the developer to indicate that this request must execute after the previous requests have completed. If the optional "callback" method returns a promise, then the request will wait for it to complete before executing the next request. To better explain this, refer to the figure shown below for the "execute()" method logic.

#### execute() Method Logic
[<img src="http://dattabase.com/wp-content/uploads/2016/11/executeMethod.png" alt="Execute Method" style="max-width:100%" />](http://dattabase.com/wp-content/uploads/2016/11/executeMethod.png)
