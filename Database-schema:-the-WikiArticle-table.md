Linguistic articles are initially written as sub-subpages of the [Articol](https://wiki.dexonline.ro/wiki/Articol) wiki page. Then they are imported automatically as records in `WikiArticle`, while any keywords therein go in the `WikiKeyword` table.
 
Column | Description
------ | -----------
`id` | Unique numeric ID.
`pageId` | MediaWiki page ID.
`revId` | MediaWiki revision number.
`title` | MediaWiki sub-subpage title.
`section` | MediaWiki subpage title.
`fullUrl` | MediaWiki full URL of the article.
`wikiContents` | Contents of the MediaWiki page in wiki syntax.
`htmlContents` | HTML version, obtained by API from MediaWiki and then postprocessed a little.
