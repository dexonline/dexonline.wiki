This table stores data for the [Word Mill](https://dexonline.ro/moara) game. It is basically derived from the `Meaning` and `Tree` tables with some statistics about difficulties.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`meaningId` | Matches `Meaning.id`.
`word` | Matches `Tree.description`.
`posMask` | A bit mask of possible parts of speech for this meaning. We need it so that we don't, for example, disguise a verb among nouns, which would make the puzzle trivial.
`internalRep` | Matches `Meaning.internalRep`.
`shown` | Number of times this record was shown in games.
`guessed` | Number of times this record was guessed correctly.
`ratio` | Ratio of `guessed` to `shown`.
