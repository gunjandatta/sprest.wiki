## [[Code Examples|OData-Code-Examples]]
### OData Query
* Custom: _string_
    * Appended to the querystring
* Expand: _Array<string>_
    * The properties to expand
* Filter: _string_
    * The filter
* GetAllItems: _boolean_
    * Flag to get all items (False by default)
    * Use this flag to get past the 5k limit
    * The result is still limited to the threshold defined for the web application
* OrderBy: _Array<string>_
    * An array of properties to order by
    * Add " desc" to the property, to reverse the order
* Select: _Array<string>_
    * An array of properties to be selected
* Skip: _number_
    * The number of results to skip
* Top: _number_
    * The max number of results to return
    * 5000 is the max limit
    * Setting the "GetAllItems" flag will get past the 5k limit