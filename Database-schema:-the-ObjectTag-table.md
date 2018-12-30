Definitions, lexemes and many other types of objects can be tagged with `Tag` objects.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`objectId` | Object being tagged. Matches `Definition.id`, `Lexeme.id` etc. depending on `objectType`.
`objectType` | Type of object being tagged. Values are defined in `ObjectTag.php`.
`tagId` | Tag being applied.
