An `AccuracyRecord` stores information about one definition that has been sampled for an `AccuracyProject`. As part of the project, an admin will look at this definition by hand and count the errors encountered.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`projectId` | Matches `AccuracyProject.id`.
`definitionId` | Matches `Definition.id`.
`reviewed` | True once an admin reviews the definition.
`errors` | Number of errors found when reviewing this definition.
