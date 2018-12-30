If a dictionary (`Source`) has an entry in this table, then it is based on another dictionary or earlier edition. The similarity can sometimes be in the high 90% range. This is useful to detect when a definition has changed between editions or, potentially, to collapse identical definitions in similar sources (though we have yet to implement this).

Column | Description
------ | -----------
`id` | Unique numeric ID.
`sourceId` | Earlier version. Matches `Source.id`.
`similarSource` | Later version. Matches `Source.id`.
