An accuracy project is a tool for evaluating editor accuracy when adding new definitions (usually these definitions come from an OCR batch). Upon creation, the system selects a random sample of definitions and creates `AccuracyRecord` records for them.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`name` | Human-readable name.
`ownerId` | User that created this project.
`userId` | User whose accuracy is being evaluated.
`sourceId` | Evaluate only definitions from this source.
`lexiconPrefix` | Evaluate only definitions starting with this prefix.
`startDate` <br> `endDate` | Evaluate only definitions from this date range.
`visibility` | Who can see the results in this report. Values defined in `AccuracyProject.php`.
`defCount` | Number of definitions matching the filters above.
`totalLength` | Sum of lengths of definitions matching the filters above.
`errorRate` | Errors found divided by characters evaluated so far.
`speed` | An estimate of the editor's speed in characters per second.
