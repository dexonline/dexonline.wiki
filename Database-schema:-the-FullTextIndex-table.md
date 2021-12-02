This table indexes the occurrences of words in definitions. Used by full-text searches.

Column | Description
------ | -----------
`lexemeId` | Matches `Lexeme.id`.
`definitionId` | Matches `Definition.id`.
`position` | Rank of the lexeme within the definition. Useful because when sorting results we prefer definitions that contain all the words in the query as closely together as possible.
