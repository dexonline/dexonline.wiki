This table stores temporary tokens for users who requested a password reset.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`userId` | Matches `User.id`.
`token` | A randomly-generated string of capital letters.
