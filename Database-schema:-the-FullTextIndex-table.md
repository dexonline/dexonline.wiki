This table indexes the occurrences of words in definitions. Used by full-text searches.

Column | Description
------ | -----------
`lexemeId` | Matches `Lexeme.id`.
`inflectionId` | Matches `Inflection.id`. Remembers the exact form of the lexeme. Not currently used.
`definitionId` | Matches `Definition.id`.
`position` | Rank of the lexeme within the definition. Useful because when showing results we prefer definitions that contain all the words in the query as closely together as possible.
