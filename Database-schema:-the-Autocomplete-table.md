This is essentially a cache of all distinct `Lexeme.formNoAccent` and `Lexeme.formUtf8General` fields. Because values in this table are already distinct, queries run considerably faster than if we queried `Lexeme` directly.

A _Lexeme_ is essentially a word. Homonyms get separate lexemes each.

Column | Description
------ | -----------
`formNoAccent` <br> `formUtf8General` | Same as the corresponding `Lexeme` columns.
