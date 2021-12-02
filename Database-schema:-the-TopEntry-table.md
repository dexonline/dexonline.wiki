Stores statistics about user contributions. Data is flushed and recomputed periodically.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`userId` | Matches `User.id`.
`hidden` | True if these contributions are from a hidden source.
`manual` | True if this record tracks data submitted manually (OCR-assisted work is also included here). False if the data was submitted programmatically.
`lastYear` | True if this record tracks data submitted in the last year, false if it tracks all-time data.
`numChars` | Number of characters submitted.
`numDefs` | Number of definitions submitted.
`lastTimestamp` | UNIX timestamp of the last submission.
