_Această pagină este în limba engleză. Dacă aveți nevoie de ajutor cu traducerea, vă rugăm să ne contactați._

_This documentation is by no means complete. Nor do we promise to keep it up to date as the schema evolves. However, we try to explain in general how the data is stored and how the tables are connected._

# Database Schema

## The `Source` table

A _Source_ is essentially a dictionary from which we import definitions. It has attributes like __name__, __author__, __publisher__ and __year__. 

## The `Definition` table

Column | Description
------ | -----------
id | Unique numeric ID.
userId | Matches __User.id__
sourceId | Matches __Source.id__
lexicon | A bit of text extracted from the beginning of the definition. This is usually, though not always, equal to the term being defined. It is not used for searching, but only for sorting definitions.
internalRep | The actual text
htmlRep | HTML-formatted text, ready for printing in a browser
status | 0 = active, 1 = temporary (not yet reviewed), 2 = deleted, 3 = hidden to non-admins

## The `Entry` table

An _Entry_ is a unit of meaning. It is a container for one or more lexemes having identical meanings. Each lexeme belongs to _exactly one entry_.

## The `Lexem` table

_(Misspelling of "lexeme")_

A _Lexeme_ is essentially a word. Homonyms get separate lexemes each.

Column | Description
------ | -----------
id | Unique numeric ID.
form | Base form of the word, including an (') for the accent. This makes it impractical for searches.
formNoAccent, formUtf8General | These two have equal values, obtained from form by removing the accent. The fields have different collates (`utf8_romanian_ci` and `utf8_general_ci`, respectively). The former is used for searches including diacritics, the latter is used for searches without diacritics, because in `utf8_general_ci` ă = â = a, ș = s and so on.
reverse | the reverse of _formNoAccent_. Only used in certain admin tools where we need suffix matching.
description | Generally used to distinguish among homonyms.
comment | Admins can add comments. All lexemes with non-empty comments are reported on the admin page and should be reviewed and fixed.
noAccent | If true, indicates that this lexeme does not need an accent. Otherwise, a report on the admin page shows all the lexems for which form does not include an accent.
consistentAccent | _True_ if the combination of form and `noAccent` is consistent. This field is automatically set by the system and is outside the user's control.
modelType, modelNumber | The declension model for this lexem
restriction | A set of case-sensitive letters indicating that this lexem only generates a subset of the allowed word forms for the lexem's model. To see which restrictions allow which forms, use the ConstraintMap table. For example, the verb a ploua (to rain) only allows third person singular form, hence the restriction I.
displayOrder | order of preference for these models. Does not imply "right" or "wrong" in the linguistic sense. It is simply used so that a lexem's models can be displayed consistently in the same order every time.
isLoc | You can probably ignore this. Indicates whether the lexem is included in LOC, the Official Word List accepted by the Romanian Scrabble Federation for all its competitions. A few moderators can modify this list.

## The `EntryDefinition` table

This links entries to definitions in a many-to-many relationship. This table may contain errors, linking definitions to the incorrect homonym (words with identical spelling but different meanings).

## The `Inflection` table

This is an unstructured list of all the possible inflected forms in Romanian, for example "Substantiv neutru, Nominativ-Acuzativ, plural, nearticulat".

Column | Description
------ | -----------
modelType | For simplicity, each inflection is only used with one part of speech as indicated here.

## The `InflectedForm` table

This stores all the inflected forms for all the lexemes. All these forms are generated according to the lexem's model type and number.

Column | Description
------ | -----------
form | The form, including an (') for the accent
formNoAccent, formUtf8General | Obtained from form by removing the apostrophe. Same rationale as for `Lexem.formNoAccent` and `Lexem.formUtf8General`.
lexemId | Matches `Lexem.id`
inflectionId | Matches `Inflection.id`
variant | 0-based counter for situations where multiple forms are accepted for the same inflection (e.g. `cântaserăm` / `cântasem`, both accepted for the past perfect, plural, 1st person).
recommended | true if the form is still in use in current speech. This corresponds to `ModelDescription.recommended`, but is cached on every `InflectedForm` for speed.

__Example:__ Here is a SQL query that lists the paradigm for "știucă":

```sql
select f.form, i.description, f.variant
  from Lexem l
  join InflectedForm f on l.id = f.lexemId
  join Inflection i on f.inflectionId = i.id
  where l.formNoAccent = 'știucă'
  order by i.rank, f.variant;
```

## The `ModelType` table

The model types roughly correspond to parts of speech. One interesting model type is T (temporary). It indicates that we do not yet have a paradigm for this lexem. An admin will have to look at it and establish the correct model type and number. Until then, we do not display any paradigm for this lexem when the user searches for it.

Column | Description
------ | -----------
canonical | Some model types have "dependants". For example A (adjective) generates the same set of forms as MF (nouns with both masculine and feminine forms, like "constructor"). We only store information about A (the canonical model).

## The `Model` table

This is the core of the inflection generator. The way we generate the inflected forms of each word is to group words into models. All the words having the same model are declensed the same way (in terms of letter transformations). Some models have thousands of words, while some models only have one word (these are basically exceptions). For every model we chose an exponent word and we enumerated its inflected forms explicitly. Then we extracted a set of "transformations" that transform the base form in each inflected form. To generate the paradigm of another lexem with the same model, we apply the same transforms.

__Example:__ Model `F117` has the exponent `c'arte` (_book_). The plural of `c'arte` is `c'ărți` (_books_). Hence, the transform list to generate the plural is:

* a -> ă
* t -> ț
* e -> i

Now if we label `p'arte` (_part_) with the same model, `F117`, we can find its plural form by applying the same transforms. The result is `p'ărți` (_parts_).

Column | Description
------ | -----------
flag | Not really used now, we used it while we were building the database to allow admins to flag models with problems.

## The `Transform` table

Transforms are essentially (from -> to) pairs. Each of the three transforms in the example above has an entry in this table.

## The `ModelDescription` table

For every model, this table lists the acceptable inflections and the way to generate them.

Column | Description
------ | -----------
id | Unique numeric ID
modelId | Matches `Model.id`
inflectionId | Matches Inflection.id
variant | 0-based counter where multiple variants are allowed for the same `inflectionId`. Matches `InflectedForm.variant`.
applOrder | When multiple letter transformations are necessary to obtain the inflected form from the base form, the order in which we apply the transforms is important, hence this field (0-based).
isLoc | Whether this (modelId, inflectionId, variant) is accepted in LOC. Only meaningful for rows where `applOrder = 0`;
recommended | true if the resulting inflected form is still in use in current speech.
transformId | Matches `Transform.id`.
accentShift | Indicates where the accent falls in the inflected form: <br> 100 - Unknown accent shift. We don't know where the accent falls, because when we initially enumerated the paradigm for this model, either the base form or the inflected form did not include an accent. <br> 101 - No accent shift. The accent falls in the exact same place as it did in the base form. This indicates that the base form and the inflected form are identical up to, and including, the accented vowel. <br> other numbers - The accent falls on this vowel, counting from the right, 1-based.
vowel | Sometimes, due to morphological phenomena, the vowel at the position indicated by `accentShift` is not the correct vowel to bear accent. So in the model's exponent, the accented vowel may be the 3rd from the right, but in other lexemes of the same model, the accented vowel could be the 4th or 2nd from the right, due mainly to diphthongs. If the vowel at position `accentShift` differs from vowel, look one letter to the left or right for vowel and put the accent on it.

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

## The `ParticipleModel` table

Lexemes labeled with the `model_type = VT` are transitive verbs and their participle form should be declined as an adjective. For example, _a speria_ (_to scare_) has the participle _speriat_ (scared), which has the usual adjective forms _speriată_, _speriați_, _speriate_ etc. Commonly, this adjective is declined according to the model `A2`, but not always. The `participleModel` indicates, for every verb model, the corresponding adjective model to be used for participles.

Column | Description
------ | -----------
id | Unique numeric ID
verbModel | The number _(not ID!)_ of the verb model. An entry in Model is guaranteed to exist with type V and number verbModel.
adjectiveModel | The number (not ID!) of the adjective model. An entry in Model is guaranteed to exist with type A and number adjectiveModel.

## The `ConstraintMap` table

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

## The `Visual` table

Contains information about definition images. Images are stored on the static server in the /img/visual folder (thumbnails in /img/visual/thumb).

Column | Description
------ | -----------
id | Unique numeric ID.
path | Image path relative to visual folder.
width | Image width.
height | Image height.
entryId | The entry to which the image corresponds.
userId | The ID of the user that has uploaded the image.
revised | A boolean value to show whether the image has been tagged. If true, then it is ready for display on the corresponding lexeme definition page.

## The `VisualTag` table

Contains information needed to draw a tag on the canvas element. This information is automatically stored from the tagging page.

Column | Description
------ | -----------
id | Unique numeric ID
imageId | The image on which the tags will be drawn.
entryId | The ID of the entry that corresponds to this tag.
label | The display value of the tag.
textXCoord | The X coordinate for the centre of the tag text.
textYCoord | The Y coordinate for the centre of the tag text.
imgXCoord | The X coordinate for the spot where the tag indicates.
imgYCoord | The Y coordinate for the spot where the tag indicates.

## The `OCRLot` table

Stores information about uploaded OCR batches.

Column | Description
------ | -----------
id | Unique numeric ID.
sourceId | Source of the OCR data. Matches Source.id.
userId | Person uploading the data. Matches User.id.
fileName, fileSize | Information about the original file.
status | Initially started, then updated to done if the upload completes normally.
startedAt | Date/time at the beginning of the upload
lastModified | Date/time upon completion.

## The `OCR` table

Stores definitions extracted from uploaded OCR batches.

Column | Description
------ | -----------
id | Unique numeric ID.
lotId | OCR lot containing this record. Matches OCRLot.id.
sourceId | Source of the OCR data (duplicates OCRLot.sourceId).
userId | Person uploading the data (duplicates OCRLot.userId).
ocrText | Definition text.
status | Initially raw, updated to published when an editor picks it up.
editorId | Editor user, either scheduled (when this field is preassigned) or occasional (when this field is NULL initially).
definitionId | Corresponding definition ID (NULL if not yet ported).
dateAdded, dateModified | timestamps for insert / last update.

## The `Tree` and `TreeEntry` tables

_Entries_ are in a many-to-many relationship to _Trees_. _Trees_ are containers for meaning hierarchies (see the _Meaning_ table).

Column | Description
------ | -----------
status | to prevent accidental data loss, trees are never deleted. They can only be marked as hidden.

## The `Meaning` table

Meanings are hierarchical: there are main meanings which can have secondary meanings.

Column | Description
------ | -----------
parentId | The ID of the parent meaning in the tree. 0 or NULL means that this meaning is a root.
displayOrder | Display order of meanings within a tree. The order is computed across all the levels.
breadcrumb | Human-readable breadcrumbs, e.g. 1, 1.1, 1.2, 1.2.1, ...
userId | User adding the meaning.
treeId | Tree to which the meaning belongs.

## The `Relation` table

_Relations_ connect _Meanings_ to _Trees_. There are currently four types of relations: synonyms, antonyms, diminutives and augmentatives.

## The `Tag` table

Tags are little bits of information like `regional`, `ironic` or `obscene`. Tags can be attached to meanings, lexemes and definitions (via the `MeaningTag`, `LexemTag` and `DefinitionTag` tables, respectively).

Column | Description
------ | -----------
parentId | ID of the parent tag. Tags are hierarchical.
