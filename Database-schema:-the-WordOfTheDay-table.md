dexonline's word of the day marks important current or past events of each day. We do this with a definition and, on most days, an image.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`userId` | User adding this record. Matches `User.id`.
`definitionId` | Matches `Definition.id`.
`displayDate` | YYYY-MM-DD string. The year or the month+date (or both) can be zero.
`priority` | Lower is better. If an admin opposes a word, they can increase its priority by 1 in the interface.
`image` | Relative path to the image of the day.
`description` | Publicly visible reason for choosing this definition.
`url` | Non-empty if the word of the day was sponsored.
`sponsor` | Link to a sponsor template in `templates/wotd-sponsors/` if the word of the day was sponsored.
