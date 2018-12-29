An accuracy project is a tool for evaluating editor accuracy when adding new definitions (usually these definitions come from an OCR batch). Upon creation, the system selects a random sample of definitions and creates `AccuracyRecord` records for them.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`name` | Human-readable name.
`ownerId` | User that created this project.
`userId` | User whose accuracy is being evaluated.