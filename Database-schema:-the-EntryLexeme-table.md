This is a mapping table, as discussed in the [[main schema page|Database schema]]. Additionally,

Column | Description
------ | -----------
main | Entries have two sets of lexemes: main lexemes (those for which `EntryLexeme.main = 1`) and variants (those for which `EntryLexeme.main = 0`). This field resides on `EntryLexeme`, not on the `Lexeme` table itself, because it is conceivable that a lexeme may be a main lexeme in one entry, but a variant in another.
