This table stores the history of `Definition` objects.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`definitionId` | Matches `Definition.id`.
`sourceId` | Matches `Definition.sourceId`.
`lexicon` | Matches `Definition.lexicon`.
`internalRep` | Matches `Definition.internalRep`.
`status` | Matches `Definition.status`.
`action` | Values defined in `DefinitionVersion.php`. Currently only updates are stored (definitions are never deleted).
`createDate` | Creation date of this `DefinitionVersion` record, a.k.a. the modification time of the `Definition`.
`modUserId` | User making the change.
