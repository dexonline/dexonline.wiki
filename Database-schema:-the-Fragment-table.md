This table describes the structure of compound lexemes like [Steaua Polară](https://dexonline.ro/definitie/Steaua%20Polar%C4%83/paradigma) or [iarbă-de-mare](https://dexonline.ro/definitie/iarb%C4%83-de-mare/paradigma).

Column | Description
------ | -----------
`id` | Unique numeric ID.
`lexemeId` | ID of the compound lexeme (e.g. _Steaua Polară_).
`partId` | ID of one fragment lexeme (e.g. _stea_ or _polar_).
`rank` | 0-based ordering of fragments within a compound lexeme (e.g. _stea_ has rank 0 and _polar_ has rank 1).
`capitalized` | True if the fragment should be capitalized (e.g. true for _stea_ and _polar_, false for _iarbă_, _de_ and _mare_).
`accented` | True if the accent of the fragment should carry over to the compound lexeme (e.g. true for _iarbă_ and _mare_, but false for the preposition _de_).
`declension` | Describes how the fragment behaves when we generate the compound lexeme's paradigm. Values are defined in `Fragment.php`. For example, _iarbă_ is declined normally, while _de_ and _mare_ are invariable. Therefore, the genitive is _ierbii-de-mare_ (not _ierbii-de-mării_ or otherwise).
