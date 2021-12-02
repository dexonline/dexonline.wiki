_Această pagină este în limba engleză. Dacă aveți nevoie de ajutor cu traducerea, vă rugăm să ne contactați._

__Note:__ Last updated December 2021. We explain the general purpose of each table and the connections between tables, so this documentation should still be useful when it's slightly outdated.

## General concepts

The **entry** is the central point that coordinates other pieces of information related to definitions. For example, there will be an entry for _pâine_ (_bread_). There will be two entries for _broască_ since it has two meanings (_frog_ or _lock_). Entries don't have a lot of information of their own.

An entry contains multiple **definitions** (the many-to-many mapping is in the `EntryDefinition` table). One entry obviously needs to hold multiple definitions (usually from different dictionaries). The converse is also true: a definition may belong to several entries. This is because sometimes dictionaries group several meanings into a single definition, whereas we decide to split them across different entries. A hypothetical example might be _urât_ (_ugly_) versus _urât_ (_boredom_).

An entry contains multiple **lexemes** (the many-to-many-mapping is in the `EntryLexeme` table). We do this to accommodate variants like _fierăstrău, ferestrău, ferăstrău, herăstrău_ (_saw_). Paper dictionaries have to list _herăstrău_ under the letter "H" in case somebody looks it up there, then provide a placeholder definition ("see _ferăstrău_"). We have no such need and we can simply say "_fierăstrău_ can also be referred to as _ferestrău, fierăstrău or herăstrău_".

The lexeme mostly holds morphological information (the conjugations / declensions). For that reason, sometimes it is useful to associate one lexeme with multiple entries. For example, _broască_ (_frog_) and _broască_ (_lock_) are declined identically, so there is no need to split the lexeme.

An entry may also contain **meaning trees.** The aim of a meaning tree is to compare and summarize all the definitions for an entry, which are often redundant and, on occasion, conflicting. We have about 20,000 published meaning trees as of December 2018. You can see them in the _sinteză_ (_synthesis_) tab where available, for example [veni](https://dexonline.ro/definitie/veni/sinteza) or [urs](https://dexonline.ro/definitie/urs/sinteza).

Meaning trees are hierarchical, thus the `Tree` object is just a placeholder for zero or more `Meaning` objects. Trees are mapped many-to-many to entries (via the `TreeEntry` table). The case where we need to associate the same tree with multiple entries is rare, but it does happen.

## Core diagram

The core business of dexonline (searches and results) revolves around these tables and mappings.

[![database schema][1]][2]

[1]: https://github.com/dexonline/dexonline/blob/master/www/img/github/schema-v3-thumb.png
[2]: https://raw.githubusercontent.com/dexonline/dexonline/master/www/img/github/schema-v3.png

## Mapping tables

Some tables link two other tables in a many-to-many relationship. These are `EntryDefinition`, `EntryLexeme`, `LexemeSource`, `MeaningSource` and `TreeEntry`. Obviously, a table named `FooBar` will link two tables named `Foo` and `Bar`. The corresponding PHP classes extend the abstract class [`Association.php`](https://github.com/dexonline/dexonline/blob/master/lib/models/Association.php), which offers some magic methods.

We use `EntryDefinition` to explain the common mechanism. Some tables can have additional fields, in which case they are also listed in the next section.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`entryId` | Entry being mapped.
`definitionId` | Definition being mapped.
`entryRank` | Rank of this entry in the list of entries for this definition. This is important so that, if we edit a definition and associate it with several entries, the order of the entries is preserved when we save the page.
`definitionRank` | Rank of this definition in the list of definitions for this entry. Same rationale as above.

## Other tables

The corresponding PHP classes are in the [lib/models](https://github.com/dexonline/dexonline/tree/master/lib/models) directory.

* [[Abbreviation|Database-schema:-the-Abbreviation-table]]
* [[AccuracyProject|Database-schema:-the-AccuracyProject-table]]
* [[AccuracyRecord|Database-schema:-the-AccuracyRecord-table]]
* [[AdsClick|Database-schema:-the-AdsClick-table]]
* [[AdsLink|Database-schema:-the-AdsLink-table]]
* [[ConstraintMap|Database-schema:-the-ConstraintMap-table]]
* [[Cookie|Database-schema:-the-Cookie-table]]
* CrawlerIgnoredUrl, CrawlerPhrase, CrawlerUrl: these tables store data for the Romanian literature crawler project, which is not under development at the moment.
* [[Definition|Database-schema:-the-Definition-table]]
* [[DefinitionSimple|Database-schema:-the-DefinitionSimple-table]]
* [[DefinitionVersion|Database-schema:-the-DefinitionVersion-table]]
* [[Entry|Database-schema:-the-Entry-table]]
* [[EntryLexeme|Database-schema:-the-EntryLexeme-table]]
* [[Fragment|Database-schema:-the-Fragment-table]]
* [[FullTextIndex|Database-schema:-the-FullTextIndex-table]]
* [[HarmonizeModel|Database-schema:-the-HarmonizeModel-table]]
* [[HarmonizeTag|Database-schema:-the-HarmonizeTag-table]]
* [[InflectedForm|Database-schema:-the-InflectedForm-table]]
* [[Inflection|Database-schema:-the-Inflection-table]]
* [[Lexeme|Database-schema:-the-Lexeme-table]]
* [[Loc|Database-schema:-the-Loc-table]]
* [[Meaning|Database-schema:-the-Meaning-table]]
* [[Mention|Database-schema:-the-Mention-table]]
* [[MillData|Database-schema:-the-MillData-table]]
* [[Model|Database-schema:-the-Model-table]]
* [[ModelDescription|Database-schema:-the-ModelDescription-table]]
* [[ModelType|Database-schema:-the-ModelType-table]]
* [[ObjectTag|Database-schema:-the-ObjectTag-table]]
* [[OCR|Database-schema:-the-OCR-table]]
* [[OCRLot|Database-schema:-the-OCRLot-table]]
* [[OrthographicReforms|Database-schema:-the-OrthographicReforms-table]]
* [[PageIndex|Database-schema:-the-PageIndex-table]]
* [[ParticipleModel|Database-schema:-the-ParticipleModel-table]]
* [[PasswordToken|Database-schema:-the-PasswordToken-table]]
* [[RandomWord|Database-schema:-the-RandomWord-table]]
* [[RecentLink|Database-schema:-the-RecentLink-table]]
* [[Relation|Database-schema:-the-Relation-table]]
* [[SimilarSource|Database-schema:-the-SimilarSource-table]]
* [[Source|Database-schema:-the-Source-table]]
* [[SourceAuthor|Database-schema:-the-SourceAuthor-table]]
* [[SourceRole|Database-schema:-the-SourceRole-table]]
* [[SourceType|Database-schema:-the-SourceType-table]]
* [[Tag|Database-schema:-the-Tag-table]]
* [[TopEntry|Database-schema:-the-TopEntry-table]]
* [[TraineeSource|Database-schema:-the-TraineeSource-table]]
* [[Transform|Database-schema:-the-Transform-table]]
* [[Tree|Database-schema:-the-Tree-table]]
* [[Typo|Database-schema:-the-Typo-table]]
* [[User|Database-schema:-the-User-table]]
* [[UserWordBookmark|Database-schema:-the-UserWordBookmark-table]]
* [[Variable|Database-schema:-the-Variable-table]]
* [[Visual|Database-schema:-the-Visual-table]]
* [[VisualTag|Database-schema:-the-VisualTag-table]]
* [[WikiArticle|Database-schema:-the-WikiArticle-table]]
* [[WikiKeyword|Database-schema:-the-WikiKeyword-table]]
* [[WordOfTheDay|Database-schema:-the-WordOfTheDay-table]]
* [[WordOfTheMonth|Database-schema:-the-WordOfTheMonth-table]]
* [[WotdArtist|Database-schema:-the-WotdArtist-table]]
* [[WotdAssignment|Database-schema:-the-WotdAssignment-table]]
