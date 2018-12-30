This table stores rules for changing a lexeme's model type and/or number when certain conditions apply. The corresponding interface is in `wwwbase/admin/harmonize.php` and `templates/admin/harmonize.tpl`.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`modelType` | The rule applies when the lexeme has this model type.
`modelNumber` | The rule applies when the lexeme has this model number. If null, the rule applies to all models of this type.
`tagId` | The rule applies when the lexeme has this tag.
`newModelType` | When applying the rule, change the model type to this value.
`newModelNumber` | When applying the rule, change the model number to this value. If null, leave the model number unchanged.

