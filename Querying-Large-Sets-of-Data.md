[[Home|Home]]
### REST Limitations
The number of results returned from REST defaults to 100 and returns a maximum of 5000.

### Getting Past the Limit
The optional "__next" property contains the url to the next batch of results, if they exist. An optional "next" method will exist when this property is present. To retrieve all results, refer to the [[OData Query documentation|OData-Query]] for information on returning all items.
