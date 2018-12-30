A _Source_ is essentially a dictionary from which we import definitions.

Column | Description
------ | -----------
`id` | Unique numeric ID
`shortName` | The short name of the source (as displayed under definitions)
`urlName` | The [URL slug](https://en.wikipedia.org/wiki/Semantic_URL#Slug) for the source
`name` | The full, official title of the source
`author` | The name of the source's author(s)
`publisher` | The publishing house
`year` | The publication year(s)
`type` | One of unofficial, specialized, official and hidden. Affects definition sort order and visibility.
`sourceTypeId` | Matches `SourceType.id`. Currently unused.
`reformId` | Matches `OrthographicReforms.id`.
`link` | URL to archive of PDF files, extracted page images etc.
`courtesyLink` <br> `courtesyText` | Matches `AdsLink.skey` if we agreed to make the source text after each definition point to the author's website.
`canContribute` <br> `canModerate` <br> `canDistribute` | Flags that dictate the permissions on the source in regards to contributing to it, moderating it, and [distribution](https://dexonline.ro/licenta).
`managerId` | User to whom general questions concerning this source should be addressed.
`displayOrder` | Order of display on various pages and dropdown fields. Customizable via drag and drop on the `/surse` page.
`defCount` <br> `ourDefCount` <br> `percentComplete` | Progress information. `defCount` is editable by admins (informed guess), while `ourDefCount` is the count of definitions we actually have from this source.
`structurable` | Whether structurists are currently working on this source.
`hasPageImages` | Should be set to true if (a) the `PageIndex` is built for this source and (b) per-page images have been uploaded to the static server. Results in the link _show original_ being visible in the definition action menu.
`dropdownOrder` | This field has no interface and should be set manually at the DB level. Sources having a value here are shown first in source dropdowns, e.g. in the advanced search form.
