This table stores `name = value` pairs that

* are required for database consistency (for example, `Schema.version`, which contains the number of the last patch applied), or simply
* don't belong anywhere else (game counters, trouble report counters).

Column | Description
------ | -----------
`id` | Unique numeric ID.
`name` | Variable name.
`value` | Variable value.
