This table stores rules for adding a tag to a lexeme when certain conditions apply. The corresponding interface is in `wwwbase/admin/harmonize.php` and `templates/admin/harmonize.tpl`.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`modelType` | The rule applies when the lexeme has this model type.
`modelNumber` | The rule applies when the lexeme has this model number. If null, the rule applies to all models of this type.
`tagId` | When applying the rule, add this tag to the lexeme.
