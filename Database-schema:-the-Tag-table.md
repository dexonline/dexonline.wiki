Tags are little bits of information like _regional_, _ironic_ or _obscene_. Tags can be attached to meanings, lexemes and definitions (via the `MeaningTag`, `LexemeTag` and `DefinitionTag` tables, respectively).

Column | Description
------ | -----------
`id` | Unique numeric ID.
`parentId` | ID of the parent tag. Tags are hierarchical.
`value` | The text of the tag.
`color` <br> `background` | Color and background of the tag, if different from the standard white on blue.
`icon` | If set, a [Bootstrap glyphicon](https://getbootstrap.com/docs/3.3/components/#glyphicons) to display to the left.
`iconOnly` | If set, display the icon only, not the `value`.
`tooltip` | If set, a message to display when the mouse pointer hovers over the tag.
