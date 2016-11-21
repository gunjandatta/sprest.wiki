[[Search|search]]
## BypassResultTypes *(Optional)*
### boolean
A boolean value that specifies whether to perform result type processing for the query.

## ClientType *(Optional)*
### string
The type of the client that issued the query.

## CollapseSpecification *(Optional)*
### string
The managed properties that are used to determine how to collapse individual search results. Results are collapsed into one or a specified number of results if they match any of the individual collapse specifications. Within a single collapse specification, results are collapsed if their properties match all individual properties in the collapse specification.

## Culture *(Optional)*
### number
The locale ID (LCID) for the query (see Locale IDs Assigned by Microsoft).

## DesiredSnippetLength *(Optional)*
### number
The preferred number of characters to display in the hit-highlighted summary generated for a search result.

## EnableFql *(Optional)*
### boolean
A boolean value that specifies whether the query uses the FAST Query Language (FQL).

## EnableInterleaving *(Optional)*
### boolean
A boolean value that specifies whether the result tables that are returned for the result block are mixed with the result tables that are returned for the original query.

## EnableNicknames *(Optional)*
### boolean
A boolean value that specifies whether the exact terms in the search query are used to find matches, or if nicknames are used also.

## EnablePhonetic *(Optional)*
### boolean
A boolean value that specifies whether the phonetic forms of the query terms are used to find matches.

## EnableOrderingHitHighlightedProperty *(Optional)*
### boolean
A boolean value that specifies whether the hit highlighted properties can be ordered.

## EnableQueryRules *(Optional)*
### boolean
A boolean value that specifies whether to enable query rules for the query.

## EnableSorting *(Optional)*
### boolean
A boolean value that specifies whether to sort search results.

## EnableStemming *(Optional)*
### boolean
A boolean value that specifies whether stemming is enabled.

## GenerateBlockRankLog *(Optional)*
### boolean
A boolean value that specifies whether to return block rank log information in the BlockRankLog property of the interleaved result table. A block rank log contains the textual information on the block score and the documents that were de-duplicated.

## HiddenConstraints *(Optional)*
### string
The additional query terms to append to the query.

## HitHighlightedMultivaluePropertyLimit *(Optional)*
### number
The number of properties to show hit highlighting for in the search results.

## HithighlightedProperties *(Optional)*
### Array<string>
The properties to highlight in the search result summary when the property value matches the search terms entered by the user.

## MaxSnippetLength *(Optional)*
### number
The maximum number of characters to display in the hit-highlighted summary generated for a search result.

## ProcessBestBets *(Optional)*
### boolean
A boolean value that specifies whether to return best bet results for the query.

## PersonalizationData *(Optional)*
### string
The GUID for the user who submitted the search query.

## ProcessPersonalFavorites *(Optional)*
### boolean
A boolean value that specifies whether to return personal favorites with the search results.

## Properties *(Optional)*
### Array<NameValuePair>
Additional properties for the query.

## QueryTag *(Optional)*
### string
Custom tags that identify the query. You can specify multiple query tags, separated by semicolons.

## QueryTemplatePropertiesUrl *(Optional)*
### string
The location of the queryparametertemplate.xml file. This file is used to enable anonymous users to make Search REST queries.

## QueryTemplate *(Optional)*
### string
A string that contains the text that replaces the query text, as part of a query transform.

## Querytext
### string
A string that contains the text for the search query

## RankingModelId *(Optional)*
### string
The ID of the ranking model to use for the query.

## RefinementFilters *(Optional)*
### Array<string>
The set of refinement filters used when issuing a refinement query. For GET requests, the RefinementFilters parameter is specified as an FQL filter. For POST requests, the RefinementFilters parameter is specified as an array of FQL filters.

## Refiners *(Optional)*
### Array<string>
The set of refiners to return in a search result.

## ReorderingRules *(Optional)*
### Array<ReorderingRulesCreationInformation>
Special rules for reordering search results. These rules can specify that documents matching certain conditions are ranked higher or lower in the results.

## ResultsURL *(Optional)*
### string
The URL for the search results page.

## RowLimit *(Optional)*
### number
The maximum number of rows overall that are returned in the search results. Compared to RowsPerPage, RowLimit is the maximum number of rows returned overall.

## RowsPerPage *(Optional)*
### number
The maximum number of rows to return per page. Compared to RowLimit, RowsPerPage refers to the maximum number of rows to return per page, and is used primarily when you want to implement paging for search results.

## SelectProperties *(Optional)*
### Array<string>
The managed properties to return in the search results. To return a managed property, set the property's retrievable flag to true in the search schema.

## SortList *(Optional)*
### Array<any>
The list of properties by which the search results are ordered.

## SourceId *(Optional)*
### string
The result source ID to use for executing the search query.

## StartRow *(Optional)*
### number
The first row that is included in the search results that are returned. You use this parameter when you want to implement paging for search results.

## SummaryLength *(Optional)*
### number
The number of characters to display in the result summary for a search result.

## Timeout *(Optional)*
### number
The amount of time in milliseconds before the query request times out. The default value is 30000.

## TrimDuplicates *(Optional)*
### boolean
A boolean value that specifies whether duplicate items are removed from the results.

## UIlanguage *(Optional)*
### number
The locale identifier (LCID) of the user interface (see Locale IDs Assigned by Microsoft).
