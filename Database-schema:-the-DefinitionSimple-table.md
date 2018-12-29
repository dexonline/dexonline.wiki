This table stores chunks of `Definition`s, broken up into individual meanings. Currently only used for the [Word Mill](https://dexonline.ro/moara) game.

Any `Definition` belongs to a single `Source`.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`definitionId` | Definition from which this chunk was extracted.
`definition` | Definition text.
`pos` | Part of speech
`millShown` | Number of times this `DefinitionSimple` was shown in a Word Mill game.
`millGuessed` | Number of times this `DefinitionSimple` was guessed correctly in a Word Mill game.
