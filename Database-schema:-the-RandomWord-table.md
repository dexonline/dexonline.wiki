This table stores a list of all words that can be shown under _random word_ on the main page. This is a subset of the lexemes and it is faster to pregenerate the list and store it here.

Column | Description
------ | -----------
`id` | Matches `Lexeme.id`.
`cuv` | The word itself. Matches `Lexeme.formNoAccent`.
`surse` | Comma-separated list of source containing this word. Each list element matches `Source.shortName`.
`seq` | Unique numeric ID.
