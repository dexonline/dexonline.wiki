This table stores pages recently visited by privileged users, so that they can quickly revisit such pages.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`userId` | Matches `User.id`.
`visitDate` | Timestamp of last visit.
`url` | Page URL.
`text` | Page title.
