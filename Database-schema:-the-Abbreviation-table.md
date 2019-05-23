Abbreviations in definition text should be pretty-printed as `<abbr>` tags and should have a tooltip indicating the long form.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`sourceId` | Matches `Source.id`.
`short` | Short form, e.g. _refl._
`internalRep` | Long form, e.g. _reflexiv_. Accepts our internal notation if HTML output is desired.
`ambiguous` | True if the short form also makes sense as a regular word. For example, _gen._ can be the abbreviation of _genitiv_, but can also be the word _gen_ (_gender_) followed by a sentence-ending period.
`caseSensitive` | True if the abbreviation only matches as given or false if it can also match in uppercase (e.g. _Refl._).
`enforced` | True if saving the definition should modify the definition text to use the short form exactly as given. Currently unused.
