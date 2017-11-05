### List
This webpart allows the developer to define a CAML or OData query, which then triggers the following events:
* onRenderContainer - An optional event to control how the webpart is rendered. The input property of this event are the list items.
* onRenderItem - The required event to return the item component. The input property of this event is the list item.

_Reference this [github project](https://github.com/gunjandatta/sprest-webparts/tree/master/src/list) for an example of using the List webpart._