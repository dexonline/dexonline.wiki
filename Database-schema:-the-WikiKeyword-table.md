When we import articles from the [Articol](https://wiki.dexonline.ro/wiki/Articol) wiki page into the `WikiArticle` table, we also parse certain wiki templates and extract keywords. These keywords trigger article links in results of searches like [focus](https://dexonline.ro/definitie/focus) or [bilion](https://dexonline.ro/definitie/bilion).

Column | Description
------ | -----------
`id` | Unique numeric ID.
`wikiArticleId` | Matches `WikiArticle.id`.
`keyword` | An actual word (string).
