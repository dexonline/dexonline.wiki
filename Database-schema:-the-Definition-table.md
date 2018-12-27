Any `Definition` belongs to a single `Source`.

Column | Description
------ | -----------
__id__ | Unique numeric ID.
__userId__ | Matches [`User.id`](#the-user-table)
__sourceId__ | Matches [`Source.id`](#the-source-table)
__lexicon__ | A bit of text extracted from the beginning of the definition. This is usually, though not always, equal to the term being defined. It is _not_ used for searching, but only for sorting definitions.
__internalRep__ | The actual text
__status__ | 0 = active <br> 1 = temporary (not yet reviewed) <br> 2 = deleted <br> 3 = hidden to non-admins
__hasAmbiguousAbbreviations__ | True if the definition contains bits of text which could be either a word in itself or an abbreviation. For example, _lat_ means _wide_, but _lat._ could be an abbreviation for _Latin_. Typically, editors can fix this by properly delimiting text as `#lat.#` for abbreviations or `##lat.##` for regular words.
__structured__ | True if a structurist has processed this definition and extracted its meanings into a meaning tree.
__volume__ <br> __page__ | Position in the original edition. Useful when we have page images to show.
