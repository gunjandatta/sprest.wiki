[[Home|home]]
        /** The locale ID (LCID) for the query (see Locale IDs Assigned by Microsoft). */
        Culture?: number;

        /** A Boolean value that specifies whether stemming is enabled. */
        EnableStemming?: boolean;

        /** A Boolean value that specifies whether to turn on query rules for this query. */
        EnableQueryRules?: boolean;

        /** A Boolean value that specifies whether to capitalize the first letter in each term in the returned query suggestions. */
        fCapitalizeFirstLetters?: boolean;

        /** A Boolean value that specifies whether to hit-highlight or format in bold the query suggestions. */
        fHitHighlighting?: boolean;

        /** A Boolean value that specifies whether to return query suggestions for prefix matches. */
        fPrefixMatchAllTerms?: boolean;

        /** A Boolean value that specifies whether to retrieve pre-query or post-query suggestions. */
        fPreQuerySuggestions?: boolean;

        /** The number of query suggestions to retrieve. Must be greater than zero (0). The default value is 5. */
        iNumberOfQuerySuggestions?: number;

        /** The number of personal results to retrieve. Must be greater than zero (0). The default value is 5. */
        iNumberOfResultSuggestions?: number;

        /** A string that contains the text for the search query */
        Querytext: string;

        /** A Boolean value that specifies whether to include people names in the returned query suggestions. */
        ShowPeopleNameSuggestions?: boolean;
