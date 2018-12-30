Meanings can mention other `Meaning`s or `Tree`s using the `[...]` and `[[...]]` notations.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`meaningId` | Meaning where this mention occurs.
`objectId` | Object being mentioned. Matches `Mention.id` or `Tree.id` depending on `objectType`.
`objectType` | 1 for `Meaning`, 2 for `Tree`. Values are defined in `Mention.php`.
