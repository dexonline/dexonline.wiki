A _Lexeme_ is essentially a word. Homonyms get separate lexemes each.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`form` | Base form of the word, including an apostrophe (`'`) for the accent. This makes it impractical for searches.
`formNoAccent` <br> `formUtf8General` | These two have equal values, obtained from `form` by removing the accent. The fields have different collates (`utf8_romanian_ci` and `utf8_general_ci`, respectively). The former is used for searches including diacritics, the latter is used for searches without diacritics, because in `utf8_general_ci` ă = â = a, ș = s and so on.
`reverse` | the reverse of _formNoAccent_. Only used in certain admin tools where we need suffix matching.
`description` | Generally used to distinguish among homonyms.
`noAccent` | If _true_, indicates that this lexeme does not need an accent. Otherwise, a report on the admin page shows all the lexemes for which `form` does not include an accent.
`consistentAccent` | _True_ if the combination of `form` and `noAccent` is consistent. This field is automatically set by the system and is outside the user's control.
`modelType` <br> `modelNumber` | The declension model for this lexeme. Note that `modelType` may be canonical (_A, F, M_ etc.) or non-canonical (_AN, MF, VT_ etc.). Specifically, in order to find the `Model` record for a lexeme, you should first look up the canonical model type using the `ModelType` table.
`restriction` | A set of case-sensitive letters ([documented here](https://wiki.dexonline.ro/wiki/Ghid_pentru_structurare#Pagina_de_editare_a_lexemului)) indicating that this lexeme only generates a subset of the allowed word forms for the lexeme's model. To see which restrictions allow which forms, use the ConstraintMap table. For example, the verb a ploua (to rain) only allows third person singular form, hence the restriction I.
`compound` | True for compound lexemes like _Steaua Polară_ (_The North Star_). See the `Fragment` table for details.
`staleParadigm` | True for lexemes whose model definition has changed. There is an admin report listing lexemes with stale paradigms. This system allows us to edit models with tens of thousands of lexemes without having to regenerate all the paradigms on the spot.
`notes` | A publicly visible explanation for how the declension model was chosen ([example](https://dexonline.ro/definitie/azbociment/paradigma)).
`hasApheresis` | Indicates that forms of this lexeme that begin with _î_ can also exist without the _î_. For the verb _a fi_ (_to be_), the popular forms _(eu) îs_ and _(el) îi_ become _-s_ and _-i_.
`hasApocope` | Indicates that certain forms of this lexeme may lose their final letter, for example _copilu-_ for _copilul_ (_the child_). This omission is called an _apocope_.
`frequency` | Relative frequency of the lexeme, normalized from 0 to 1. This was computed a long time ago, using dexonline's definition bodies, and is not very reliable.
`hyphenations` | Comma-separated list of the lexeme's hyphenations. Can be empty.
`pronunciations` | Comma-separated list of the lexeme's pronunciations. Can be empty.
`stopWord` | True for stop words which should be excluded from full-text searches. These include prepositions, articles and other secondary parts of speech. This greatly reduces the size of the full-text index table.
