Lexemes having `modelType = 'VT'` are transitive verbs and their participle form should be declined as an adjective. For example, _a speria_ (_to scare_) has the participle _speriat_ (_scared_), which has the usual adjective forms _speriată_, _speriați_, _speriate_ etc. Commonly, this adjective is declined according to the model A2, but not always. The `participleModel` indicates, for every verb model, the corresponding adjective model to be used for participles.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`verbModel` | The number of the verb model. A record in `Model` is guaranteed to exist with `modelType ='V'` and `number = '<verbModel>'`.
`adjectiveModel` | The number of the adjective model. A record in Model is guaranteed to exist with `modelType = 'A'` and `number = '<adjectiveModel>'`.

