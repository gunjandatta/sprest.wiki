## [[Back|Home]]
##### Taxonomy Interfaces
###### ITerm
| **Name** | **Type** |
| --- | --- |
| info | _ITermInfo_ |
| parent | _ITerm_ |

###### ITermInfo
| **Name** | **Type** | **Description** |
| --- | --- | --- |
| **description** | _string_ | The term description |
| **id** | _string_ | The term id |
| **name** | _string_ | The term name |
| **parent** | _ITerm_ | The parent term |
| **path** | _Array<string>_ | The term path |
| **pathAsString** | _string_ | The term path as a string |
| **props** | _{ [key: string]: string; }_ | The term custom properties

##### Taxonomy Methods
| **Name** | **Parameters** | **Return Type** | **Description** |
| --- | --- | --- | --- |
| findById | _term: ITerm, termId: string_ | _ITerm_ | Searches a term for the specified id. |
| findByName | _term: ITerm, termName: string_ | _ITerm_ | Searches a term for the specified name. |
| getTermsById | _termStoreId: string, termSetId: string_ | PromiseLike<Array<ITermInfo>> | Gets the terms of a terms set. |
| getTermSetById | _termStoreId: string, termSetId: string_ | PromiseLike<ArraITerm> | Gets the terms of a terms set. |
| getTermsFromDefaultSC | _termSetName: string_ | PromiseLike<Array<ITermInfo>> | Gets the terms of a term set, from the site collection's term store. |
| getTermSetFromDefaultSC | _termSetName: string_ | PromiseLike<ITerm> | Gets the terms of a term set, from the site collection's term store. |
| getTermsByGroupName | _termSetName: string, groupName: string_ | PromiseLike<Array<ITermInfo>> | Gets the terms of a term set. |
| getTermSetByGroupName | _termSetName: string, groupName: string_ | PromiseLike<ITerm> | Gets the terms of a term set. |
| toArray | _term: ITerm_ | Array<ITermInfo> | Converts a term to an array of term information. |
| toFieldValue | _term: ITerm | ITermInfo_ | any | Converts the term to the field value, formatted for updating an item in the REST API. |
| toFieldMultiValue | _term: Array<ITerm | ITermInfo>_ | any | Converts an array of terms to the multi-field value, formatted for updating an item in the REST API. |
| toObject | _Array<ITermInfo>_ | ITerm | Converts an array of term information to a term. |