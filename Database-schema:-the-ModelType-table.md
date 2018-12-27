Model types roughly correspond to parts of speech. One interesting model type is T (temporary). It indicates that we do not yet have a paradigm for this lexeme. An admin will have to look at it and establish the correct model type and number. Until then, we do not display any paradigm for this lexeme when the user searches for it.

Column | Description
------ | -----------
`code` | One- or two- letter abbreviation of the part of speech.
`description` | Full name of the model type.
`canonical` | Some model types have "dependants". For example A (adjective) generates the same set of forms as MF (nouns with both masculine and feminine forms, like _constructor_). Lexemes can have either the A or the MF `modelType`. The `Model` table only contains records for the A models (the canonical models). When we wish to find the model for an MF lexeme, we query the corresponding A model.
