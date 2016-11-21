[[Home|Home]]
## bufferFl *Optional*
###  boolean
True if the expected request returns an array buffer.

## BypassResultTypes *Optional*
### boolean
/** A Boolean value that specifies whether to perform result type processing for the query. */

/** The type of the client that issued the query. */
ClientType?: string;

/** The managed properties that are used to determine how to collapse individual search results. Results are collapsed into one or a specified number of results if they match any of the individual collapse specifications. Within a single collapse specification, results are collapsed if their properties match all individual properties in the collapse specification. */
CollapseSpecification?: string;

/** The locale ID (LCID) for the query (see Locale IDs Assigned by Microsoft). */
Culture?: number;

/** The preferred number of characters to display in the hit-highlighted summary generated for a search result. */
DesiredSnippetLength?: number;

/** A Boolean value that specifies whether the query uses the FAST Query Language (FQL). */
EnableFql?: boolean;

/** A Boolean value that specifies whether the result tables that are returned for the result block are mixed with the result tables that are returned for the original query. */
EnableInterleaving?: boolean;

/** A Boolean value that specifies whether the exact terms in the search query are used to find matches, or if nicknames are used also. */
EnableNicknames?: boolean;

/** A Boolean value that specifies whether the phonetic forms of the query terms are used to find matches. */
EnablePhonetic?: boolean;

/** A Boolean value that specifies whether the hit highlighted properties can be ordered. */
EnableOrderingHitHighlightedProperty?: boolean;

/** A Boolean value that specifies whether to enable query rules for the query. */
EnableQueryRules?: boolean;

/** A Boolean value that specifies whether to sort search results. */
EnableSorting?: boolean;

/** A Boolean value that specifies whether stemming is enabled. */
EnableStemming?: boolean;

/** A Boolean value that specifies whether to return block rank log information in the BlockRankLog property of the interleaved result table. A block rank log contains the textual information on the block score and the documents that were de-duplicated. */
GenerateBlockRankLog?: boolean;

/** The additional query terms to append to the query. */
HiddenConstraints?: string;

/** The number of properties to show hit highlighting for in the search results. */
HitHighlightedMultivaluePropertyLimit?: number;

/** The properties to highlight in the search result summary when the property value matches the search terms entered by the user. */
HithighlightedProperties?: Array<string>;

/** The maximum number of characters to display in the hit-highlighted summary generated for a search result. */
MaxSnippetLength?: number;

/**A Boolean value that specifies whether to return best bet results for the query. */
ProcessBestBets?: boolean;

/** The GUID for the user who submitted the search query. */
PersonalizationData?: string;

/** A Boolean value that specifies whether to return personal favorites with the search results. */
ProcessPersonalFavorites?: boolean;

/** Additional properties for the query. */
Properties?: Array<NameValuePair>;

/** Custom tags that identify the query. You can specify multiple query tags, separated by semicolons. */
QueryTag?: string;

/** The location of the queryparametertemplate.xml file. This file is used to enable anonymous users to make Search REST queries. */
QueryTemplatePropertiesUrl?: string;

/** A string that contains the text that replaces the query text, as part of a query transform. */
QueryTemplate?: string;

/** A string that contains the text for the search query */
Querytext: string;

/** The ID of the ranking model to use for the query. */
RankingModelId?: string;

/** The set of refinement filters used when issuing a refinement query. For GET requests, the RefinementFilters parameter is specified as an FQL filter. For POST requests, the RefinementFilters parameter is specified as an array of FQL filters. */
RefinementFilters?: Array<string>;

/** The set of refiners to return in a search result. */
Refiners?: Array<string>;

/** Special rules for reordering search results. These rules can specify that documents matching certain conditions are ranked higher or lower in the results. */
ReorderingRules?: Array<ReorderingRulesCreationInformation>

/** The URL for the search results page. */
ResultsURL?: string;

/** The maximum number of rows overall that are returned in the search results. Compared to RowsPerPage, RowLimit is the maximum number of rows returned overall. */
RowLimit?: number;

/** The maximum number of rows to return per page. Compared to RowLimit, RowsPerPage refers to the maximum number of rows to return per page, and is used primarily when you want to implement paging for search results. */
RowsPerPage?: number;

/** The managed properties to return in the search results. To return a managed property, set the property's retrievable flag to true in the search schema. */
SelectProperties?: Array<string>;

/** The list of properties by which the search results are ordered. */
SortList?: Array<any>;

/** The result source ID to use for executing the search query. */
SourceId?: string;

/** The first row that is included in the search results that are returned. You use this parameter when you want to implement paging for search results. */
StartRow?: number;

/** The number of characters to display in the result summary for a search result. */
SummaryLength?: number;

/** The amount of time in milliseconds before the query request times out. The default value is 30000. */
Timeout?: number;

/** A Boolean value that specifies whether duplicate items are removed from the results. */
TrimDuplicates?: boolean;

/** The locale identifier (LCID) of the user interface (see Locale IDs Assigned by Microsoft). */
UIlanguage?: number;
