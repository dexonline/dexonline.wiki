In order to be able to show the original page (scanned image) for a given definition, we need to have an index of the first words on every page of the printed edition.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`sourceId` | Matches `Source.id`.
`volume` | Volume number for multiple-volume dictionaries. Set to 1 for single-volume dictionaries.
`page` | Page number, starting with the first page that contains definitions (we don't index the introduction).
`word` | First word appearing on page `page`.
`number` | For homonyms, numeric index of the word. Useful if _foobar<sup>3</sup>_ is the first word on its page, since for _foobar<sup>1</sup>_ and _foobar<sup>2</sup>_ we should present the previous page.
