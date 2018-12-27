_Această pagină este în limba engleză. Dacă aveți nevoie de ajutor cu traducerea, vă rugăm să ne contactați._

__Note:__ This documentation is by no means complete. Nor do we promise to keep it up to date as the schema evolves. However, we try to explain in general how the data is stored and how the tables are connected.

[![database schema][1]][2]

[1]: https://github.com/dexonline/dexonline/blob/master/wwwbase/img/github/schema-v2-thumb.png
[2]: https://raw.githubusercontent.com/dexonline/dexonline/master/wwwbase/img/github/schema-v2.png

### Table of Contents
[General concepts](#general)  
[The Source table](#source)  
[The Definition table](#definition)  
[The Entry table](#entry)  
[The EntryDefinition table](#entryDefinition)  
[The EntryLexeme table](#entryLexeme)  
[The Lexeme table](#lexeme)  
[The Inflection table](#inflection)  
[The InflectedForm table](#inflectedForm)  
[The ModelType table](#modelType)  
[The Model table](#model)  
[The Transform table](#transform)  
[The ModelDescription table](#modelDescription)  
[The ParticipleModel table](#participleModel)  
[The ConstraintMap table](#constraintMap)  
[The Visual table](#visual)  
[The VisualTag table](#visualTag)  
[The OCRLot table](#ocrLot)  
[The OCR table](#ocr)  
[The Tree and TreeEntry tables](#tree)  
[The Meaning table](#meaning)  
[The Relation table](#relation)  
[The Tag table](#tag)  

<a name="general"/>

## General concepts

The **entry** is the central point that coordinates other pieces of information related to definitions. For example, there will be an entry for _pâine_ (_bread_). There will be two entries for _broască_ since it has two meanings (_frog_ or _lock_). Entries don't have a lot of information of their own.

An entry contains multiple **definitions** (the many-to-many mapping is in the `EntryDefinition` table). One entry obviously needs to hold multiple definitions (usually from different dictionaries). The converse is also true: a definition may belong to several entries. This is because sometimes dictionaries group several meanings into a single definition, whereas we decide to split them across different entries. A hypothetical example might be _urât_ (_ugly_) versus _urât_ (_boredom_).

An entry contains multiple **lexemes** (the many-to-many-mapping is in the `EntryLexeme` table). We do this to accommodate variants like _fierăstrău, ferestrău, ferăstrău, herăstrău_ (_saw_). Paper dictionaries have to list _herăstrău_ under the letter "H" in case somebody looks it up there, then provide a placeholder definition ("see _ferăstrău_"). We have no such need and we can simply say "_fierăstrău_ can also be referred to as _ferestrău, fierăstrău or herăstrău_".

The lexeme mostly holds morphological information (the conjugations / declensions). For that reason, sometimes it is useful to associate one lexeme with multiple entries. For example, _broască_ (_frog_) and _broască_ (_lock_) are declined identically, so there is no need to split the lexeme.

An entry may also contain **meaning trees.** The aim of a meaning tree is to compare and summarize all the definitions for an entry, which are often redundant and, on occasion, conflicting. We have about 20,000 published meaning trees as of December 2018. You can see them in the _sinteză_ (_synthesis_) tab where available, for example [veni](https://dexonline.ro/definitie/veni/sinteza) or [urs](https://dexonline.ro/definitie/urs/sinteza).

Meaning trees are hierarchical, thus the `Tree` object is just a placeholder for zero or more `Meaning` objects. Trees are mapped many-to-many to entries (via the `TreeEntry` table). The case where we need to associate the same tree with multiple entries is rare, but it does happen.

<a name="source"/>

## The `Source` table

Source: [Source.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Source.php)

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

<a name="definition"/>

## The `Definition` table

Source: [Definition.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Definition.php)

Any [`Definition`](#the-definition-table) belongs to a single [`Source`](#the-source-table).

Column | Description
------ | -----------
__id__ | Unique numeric ID.
__userId__ | Matches [`User.id`](#the-user-table)
__sourceId__ | Matches [`Source.id`](#the-source-table)
__lexicon__ | A bit of text extracted from the beginning of the definition. This is usually, though not always, equal to the term being defined. It is _not_ used for searching, but only for sorting definitions.
__internalRep__ | The actual text
__status__ | 0 = active <br> 1 = temporary (not yet reviewed) <br> 2 = deleted <br> 3 = hidden to non-admins
__hasAmbiguousAbbreviations__ | True if the definition contains bits of text which could be either a word in itself or an abbreviation. For example, _lat_ means _wide_, but _lat._ could be an abbreviation for _Latin_. Typically, editors can fix this by properly delimiting text as `#lat.#` for abbreviations or `##lat.##` for regular words.
__structured__ | True if a structurist has processed this definition and extracted its meanings into a meaning tree.
__volume__ <br> __page__ | Position in the original edition. Useful when we have page images to show.

<a name="entry"/>

## The `Entry` table

Source: [Entry.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Entry.php)

An [`Entry`](#the-entry-table) is a unit of meaning. It is a container for one or more lexemes, definitions, and meaning trees.

Column | Description
------ | -----------
__id__ | Unique numeric ID.
__description__ | Free text, publicly visible.
__structuristId__ <br> __structStatus__ | Owner of the structuring effort for this entry and progress status.
__adult__ | True if the entry deals with topics unsuitable for children. Used to hide ads on affected pages.

<a name="entryDefinition"/>

## The `EntryDefinition` table

Source: [EntryDefinition.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/EntryDefinition.php)

This table links [`Entry`](#the-entry-table) to [`Definition`](#the-definition-table) in a many-to-many relationship. This table may contain errors, linking definitions to the incorrect homonym (words with identical spelling but different meanings).

<a name="entryLexeme"/>

## The `EntryLexeme` table

Source: [EntryLexeme.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/EntryLexeme.php)

This table links [`Entry`](#the-entry-table) to [`Lexeme`](#the-lexeme-table) in a many-to-many relationship.

<a name="lexeme"/>

## The `Lexeme` table

Source: [Lexeme.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Lexeme.php)

A _Lexeme_ is essentially a word. Homonyms get separate lexemes each.

Column | Description
------ | -----------
__id__ | Unique numeric ID.
__form__ | Base form of the word, including an apostrophe (`'`) for the accent. This makes it impractical for searches.
__formNoAccent__ <br> __formUtf8General__ | These two have equal values, obtained from `form` by removing the accent. The fields have different collates (`utf8_romanian_ci` and `utf8_general_ci`, respectively). The former is used for searches including diacritics, the latter is used for searches without diacritics, because in `utf8_general_ci` ă = â = a, ș = s and so on.
__reverse__ | the reverse of _formNoAccent_. Only used in certain admin tools where we need suffix matching.
__description__ | Generally used to distinguish among homonyms.
__noAccent__ | If _true_, indicates that this lexeme does not need an accent. Otherwise, a report on the admin page shows all the lexemes for which `form` does not include an accent.
__consistentAccent__ | _True_ if the combination of `form` and `noAccent` is consistent. This field is automatically set by the system and is outside the user's control.
__modelType__ <br> __modelNumber__ | The declension model for this lexeme. Note that `modelType` may be canonical (_A, F, M_ etc.) or non-canonical (_AN, MF, VT_ etc.). Specifically, in order to find the `Model` record for a lexeme, you should first look up the canonical model type using the `ModelType` table.
__restriction__ | A set of case-sensitive letters ([documented here](https://wiki.dexonline.ro/wiki/Ghid_pentru_structurare#Pagina_de_editare_a_lexemului)) indicating that this lexeme only generates a subset of the allowed word forms for the lexeme's model. To see which restrictions allow which forms, use the ConstraintMap table. For example, the verb a ploua (to rain) only allows third person singular form, hence the restriction I.
__compound__ | True for compound lexemes like _Steaua Polară_ (_The North Star_). See the `Fragment` table for details.
__staleParadigm__ | True for lexemes whose model definition has changed. There is an admin report listing lexemes with stale paradigms. This system allows us to edit models with tens of thousands of lexemes without having to regenerate all the paradigms on the spot.
__notes__ | A publicly visible explanation for how the declension model was chosen ([example](https://dexonline.ro/definitie/azbociment/paradigma)).
__hasApheresis__ | Indicates that forms of this lexeme that begin with _î_ can also exist without the _î_. For the verb _a fi_ (_to be_), the popular forms _(eu) îs_ and _(el) îi_ become _-s_ and _-i_.
__hasApocope__ | Indicates that certain forms of this lexeme may lose their final letter, for example _copilu-_ for _copilul_ (_the child_). This omission is called an _apocope_.
__frequency__ | Relative frequency of the lexeme, normalized from 0 to 1. This was computed a long time ago, using dexonline's definition bodies, and is not very reliable.
__hyphenations__ | Comma-separated list of the lexeme's hyphenations. Can be empty.
__pronunciations__ | Comma-separated list of the lexeme's pronunciations. Can be empty.
__stopWord__ | True for stop words which should be excluded from full-text searches. These include prepositions, articles and other secondary parts of speech. This greatly reduces the size of the full-text index table.

<a name="inflection"/>

## The `Inflection` table

Source: [Inflection.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Inflection.php)

This is an unstructured list of all the possible inflected forms in Romanian, for example "Substantiv neutru, Nominativ-Acuzativ, plural, nearticulat".

Column | Description
------ | -----------
__modelType__ | For simplicity, each inflection is only used with one part of speech as indicated here.

<a name="inflectedForm"/>

## The `InflectedForm` table

Source: [InflectedForm.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/InflectedForm.php)

This stores all the inflected forms for all the lexemes. All these forms are generated according to the lexeme's model type and number.

Column | Description
------ | -----------
__form__ | The form, including an (') for the accent
__formNoAccent__ <br> __formUtf8General__ | Obtained from form by removing the apostrophe. Same rationale as for [`Lexeme.formNoAccent`](#the-lexeme-table) and [`Lexeme.formUtf8General`](#the-lexeme-table).
__lexemeId__ | Matches [`Lexeme.id`](#the-lexeme-table)
__inflectionId__ | Matches [`Inflection.id`](#the-inflection-table)
__variant__ | 0-based counter for situations where multiple forms are accepted for the same inflection (e.g. `cântaserăm` / `cântasem`, both accepted for the past perfect, plural, 1st person).
__recommended__ | true if the form is still in use in current speech. This corresponds to `ModelDescription.recommended`, but is cached on every `InflectedForm` for speed.
__apheresis__ | true if this form was generated through apheresis (has lost the initial letter).
__apocope__ | true if this form was generated through apocope (has lost the final letter).

__Example:__ Here is a SQL query that lists the paradigm for "știucă":

```sql
select f.form, i.description, f.variant
  from Lexeme l
  join InflectedForm f on l.id = f.lexemeId
  join Inflection i on f.inflectionId = i.id
  where l.formNoAccent = 'știucă'
  order by i.rank, f.variant;
```

<a name="modelType"/>

## The `ModelType` table

Source: [ModelType.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/ModelType.php)

The model types roughly correspond to parts of speech. One interesting model type is T (temporary). It indicates that we do not yet have a paradigm for this lexeme. An admin will have to look at it and establish the correct model type and number. Until then, we do not display any paradigm for this lexeme when the user searches for it.

Column | Description
------ | -----------
__canonical__ | Some model types have "dependants". For example A (adjective) generates the same set of forms as MF (nouns with both masculine and feminine forms, like "constructor"). We only store information about A (the canonical model).

<a name="model"/>

## The `Model` table

Source: [FlexModel.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/FlexModel.php)

This is the core of the inflection generator. The way we generate the inflected forms of each word is to group words into models. All the words having the same model are declensed the same way (in terms of letter transformations). Some models have thousands of words, while some models only have one word (these are basically exceptions). For every model we chose an exponent word and we enumerated its inflected forms explicitly. Then we extracted a set of "transformations" that transform the base form in each inflected form. To generate the paradigm of another lexeme with the same model, we apply the same transforms.

__Example:__ Model `F117` has the exponent `c'arte` (_book_). The plural of `c'arte` is `c'ărți` (_books_). Hence, the transform list to generate the plural is:

* a -> ă
* t -> ț
* e -> i

Now if we label `p'arte` (_part_) with the same model, `F117`, we can find its plural form by applying the same transforms. The result is `p'ărți` (_parts_).

Column | Description
------ | -----------
__flag__ | Not really used now, we used it while we were building the database to allow admins to flag models with problems.

<a name="transform"/>

## The `Transform` table

Source: [Transform.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Transform.php)

Transforms are essentially (from -> to) pairs. Each of the three transforms in the example above has an entry in this table.

<a name="modelDescription"/>

## The `ModelDescription` table

Source: [ModelDescription.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/ModelDescription.php)

For every model, this table lists the acceptable inflections and the way to generate them.

Column | Description
------ | -----------
__id__ | Unique numeric ID
__modelId__ | Matches [`Model.id`](#the-model-table)
__inflectionId__ | Matches [`Inflection.id`](#the-inflection-table)
__variant__ | 0-based counter where multiple variants are allowed for the same `inflectionId`. Matches [`InflectedForm.variant`](#the-inflectedform-table).
__applOrder__ | When multiple letter transformations are necessary to obtain the inflected form from the base form, the order in which we apply the transforms is important, hence this field (0-based).
__recommended__ | true if the resulting inflected form is still in use in current speech.
__apocope__ | true if lexemes of this model can lose the final letter for this inflected form.
__transformId__ | Matches [`Transform.id`](#the-transform-table).
__accentShift__ | Indicates where the accent falls in the inflected form: <br> 100 - Unknown accent shift. We don't know where the accent falls, because when we initially enumerated the paradigm for this model, either the base form or the inflected form did not include an accent. <br> 101 - No accent shift. The accent falls in the exact same place as it did in the base form. This indicates that the base form and the inflected form are identical up to, and including, the accented vowel. <br> other numbers - The accent falls on this vowel, counting from the right, 1-based.
__vowel__ | Sometimes, due to morphological phenomena, the vowel at the position indicated by `accentShift` is not the correct vowel to bear accent. So in the model's exponent, the accented vowel may be the 3rd from the right, but in other lexemes of the same model, the accented vowel could be the 4th or 2nd from the right, due mainly to diphthongs. If the vowel at position `accentShift` differs from vowel, look one letter to the left or right for vowel and put the accent on it.

__Example:__ Here is how to find the paradigm for `c'arte`, the exponent for `F117`:

```sql
select exponent, Inflection.description, variant, applOrder,
       accentShift, vowel, transfFrom, transfTo
  from Model, ModelDescription, Inflection, Transform
  where Model.id = modelId
    and transformId = Transform.id
    and inflectionId = Inflection.id
    and Model.ModelType = 'F'
    and Model.number = '117'
  order by inflectionId, variant, applOrder;
```

<a name="participleModel"/>

## The `ParticipleModel` table

Source: [ParticipleModel.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/ParticipleModel.php)

Lexemes labeled with the `model_type = VT` are transitive verbs and their participle form should be declined as an adjective. For example, _a speria_ (_to scare_) has the participle _speriat_ (scared), which has the usual adjective forms _speriată_, _speriați_, _speriate_ etc. Commonly, this adjective is declined according to the model `A2`, but not always. The `participleModel` indicates, for every verb model, the corresponding adjective model to be used for participles.

Column | Description
------ | -----------
__id__ | Unique numeric ID
__verbModel__ | The number _(not ID!)_ of the verb model. An entry in Model is guaranteed to exist with type V and number verbModel.
__adjectiveModel__ | The number (not ID!) of the adjective model. An entry in Model is guaranteed to exist with type A and number adjectiveModel.

<a name="constraintMap"/>

## The `ConstraintMap` table

Source: [ConstraintMap.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/ConstraintMap.php)

For each restriction, this table lists the forbidden inflected forms. For example, if an 'M' model (masculine noun) is tagged with the restriction 'S', then it will only generate singular forms, as shown by the query:

```sql
select *
  from Inflection
  where modelType = 'M'
    and id not in (
      select inflectionId
      from ConstraintMap
        where code = 'S'
    );
```

With the addition of the vocative case, we ran into situations where the model allows two forms (copil -> copilule and copile), but some lexemes only have one of these (cal -> calule, but not cale). Hence, the variant field in ConstraintMap specifies the number of the forbidden variant (0-based). The special value -1 forbids all variants.

List of constraints:

* S = singular
* P = plural
* U = unipersonal (verbs only)
* I = impersonal (verbs only)
* T = past tenses (verbs only)
* V = first form of the singular masculine/neutral vocative only
* v = second form of the singular masculine/neutral vocative only
* W = first form of the singular feminine vocative only
* w = second form of the singular feminine vocative only

<a name="visual"/>

## The `Visual` table

Source: [Visual.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Visual.php)

Contains information about definition images. Images are stored on the static server in the /img/visual folder (thumbnails in /img/visual/thumb).

Column | Description
------ | -----------
__id__ | Unique numeric ID.
__path__ | Image path relative to visual folder.
__width__ | Image width.
__height__ | Image height.
__entryId__ | The entry to which the image corresponds.
__userId__ | The ID of the user that has uploaded the image.
__revised__ | A boolean value to show whether the image has been tagged. If true, then it is ready for display on the corresponding lexeme definition page.

<a name="visualTag"/>

## The `VisualTag` table

Source: [VisualTag.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/VisualTag.php)

Contains information needed to draw a tag on the canvas element. This information is automatically stored from the tagging page.

Column | Description
------ | -----------
__id__ | Unique numeric ID
__imageId__ | The image on which the tags will be drawn.
__entryId__ | The ID of the entry that corresponds to this tag.
__label__ | The display value of the tag.
__textXCoord__ | The X coordinate for the centre of the tag text.
__textYCoord__ | The Y coordinate for the centre of the tag text.
__imgXCoord__ | The X coordinate for the spot where the tag indicates.
__imgYCoord__ | The Y coordinate for the spot where the tag indicates.

<a name="ocrLot"/>

## The `OCRLot` table

Source: [OCRLot.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/OCRLot.php)

Stores information about uploaded OCR batches.

Column | Description
------ | -----------
__id__ | Unique numeric ID.
__sourceId__ | Source of the OCR data. Matches [`Source.id`](#the-source-table).
__userId__ | Person uploading the data. Matches [`User.id`](#the-user-table).
__fileName__ <br> __fileSize__ | Information about the original file.
__status__ | Initially started, then updated to done if the upload completes normally.
__startedAt__ | Date/time at the beginning of the upload
__lastModified__ | Date/time upon completion.

<a name="ocr"/>

## The `OCR` table

Source: [OCR.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/OCR.php)

Stores definitions extracted from uploaded OCR batches.

Column | Description
------ | -----------
__id__ | Unique numeric ID.
__lotId__ | OCR lot containing this record. Matches [`OCRLot.id`](#the-ocrlot-table).
__sourceId__ | Source of the OCR data (duplicates [`OCRLot.sourceId`](#the-ocrlot-table)).
__userId__ | Person uploading the data (duplicates [`OCRLot.userId`](#the-ocrlot-table)).
__ocrText__ | Definition text.
__status__ | Initially raw, updated to published when an editor picks it up.
__editorId__ | Editor user, either scheduled (when this field is preassigned) or occasional (when this field is NULL initially).
__definitionId__ | Corresponding definition ID (NULL if not yet ported).
__dateAdded__ <br> __dateModified__ | timestamps for insert / last update.

<a name="tree"/>

## The `Tree` and `TreeEntry` tables

Source: [Tree.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Tree.php) and [TreeEntry.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/TreeEntry.php)

_Entries_ are in a many-to-many relationship to _Trees_. _Trees_ are containers for meaning hierarchies (see the _Meaning_ table).

Column | Description
------ | -----------
__status__ | to prevent accidental data loss, trees are never deleted. They can only be marked as hidden.

<a name="meaning"/>

## The `Meaning` table

Source: [Meaning.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Meaning.php)

Meanings are hierarchical: there are main meanings which can have secondary meanings.

Column | Description
------ | -----------
__parentId__ | The ID of the parent meaning in the tree. 0 or NULL means that this meaning is a root.
__displayOrder__ | Display order of meanings within a tree. The order is computed across all the levels.
__breadcrumb__ | Human-readable breadcrumbs, e.g. 1, 1.1, 1.2, 1.2.1, ...
__userId__ | User adding the meaning.
__treeId__ | Tree to which the meaning belongs.

<a name="relation"/>

## The `Relation` table

Source: [Relation.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Relation.php)

_Relations_ connect _Meanings_ to _Trees_. There are currently four types of relations: synonyms, antonyms, diminutives and augmentatives.

<a name="tag"/>

## The `Tag` table

Source: [Tag.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/Tag.php)

Tags are little bits of information like `regional`, `ironic` or `obscene`. Tags can be attached to meanings, lexemes and definitions (via the `MeaningTag`, `LexemeTag` and `DefinitionTag` tables, respectively).

Column | Description
------ | -----------
__parentId__ | ID of the parent tag. Tags are hierarchical.

