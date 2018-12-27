## The `Source` table

A _Source_ is essentially a dictionary from which we import definitions.

Column | Description
------ | -----------
__id__ | Unique numeric ID
__shortName__ | The short name of the source (as displayed under definitions)
__urlName__ | The [URL slug](https://en.wikipedia.org/wiki/Semantic_URL#Slug) for the source
__name__ | The full, official title of the source
__author__ | The name of the source's author(s)
__publisher__ | The publishing house
__year__ | The publication year(s)
__type__ | One of unofficial, specialized, official and hidden. Affects definition sort order and visibility.
__sourceTypeId__ | Matches `SourceType.id`. Currently unused.
__link__ | URL to archive of PDF files, extracted page images etc.
__courtesyLink__ <br> __courtesyText__ | Matches `AdsLink.skey` if we agreed to make the source text after each definition point to the author's website.
__canContribute__ <br> __canModerate__ <br> __canDistribute__ | Flags that dictate the permissions on the source in regards to contributing to it, moderating it, and [distribution](https://dexonline.ro/licenta).
__managerId__ | User to whom general questions concerning this source should be addressed.
__displayOrder__ | Order of display on various pages and dropdown fields. Customizable via drag and drop on the `/surse` page.
__defCount__ <br> __ourDefCount__ <br> __percentComplete__ | Progress information. __defCount__ is editable by admins (informed guess), while __ourDefCount__ is the count of definitions we actually have from this source.
__structurable__ | Whether structurists are currently working on this source.
__hasPageImages__ | Should be set to true if (a) the `PageIndex` is built for this source and (b) per-page images have been uploaded to the static server. Results in the link _show original_ being visible in the definition action menu.
__dropdownOrder__ | This field has no interface and should be set manually at the DB level. Sources having a value here are shown first in source dropdowns, e.g. in the advanced search form.
