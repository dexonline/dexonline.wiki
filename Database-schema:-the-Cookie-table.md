This stores user login cookies.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`userId` | Matches `User.id`.
`cookieString` | A random string of capital letters. If the user presents a login cookie with the same value, we log him in automatically.

