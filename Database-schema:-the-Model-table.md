__Note:__ The PHP class is [FlexModel.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/FlexModel.php). The name `Model` is reserved by the Idiorm library.

This is the core of the inflection generator. The way we generate the inflected forms of each word is to group words into models. All the words having the same model are declensed the same way (in terms of letter transformations), for example _carte_ (_book_) and _parte_ (_part_). Some models group thousands of words, while some models only have one word (these are basically exceptions). For every model we chose an exponent word and we enumerated its inflected forms explicitly. Then we extracted a set of "transformations" that transform the base form into each inflected form. To generate the paradigm of another lexeme with the same model, we apply the same transforms.

__Example:__ Model F117 has the exponent _c'arte_. The plural of _c'arte_ is _c'ărți_ (_books_). Hence, the transform list to generate the plural is:

* a -> ă
* t -> ț
* e -> i

Now if we label _p'arte_ with the same model, F117, we can find its plural form by applying the same transforms. The result is _p'ărți_ (_parts_).

Column | Description
------ | -----------
`modelType` | Roughly corresponds to parts of speech. Canonical models from `ModelType` have at least one model here, while non-canonical models have no models here.
`number` | Misleadingly, this is a string field, since we started having model numbers like _123.1_ or _123-ri_. Different numbers for the same `modelType` describe various ways to generate inflected forms. For example, feminine nouns can have plurals in _-e_ (_casă - case_) or in _-i_ (_inimă - inimi_).
`description` | A few words describing the rationale behind this particular model. For example, M3 (_bărbat - bărbați_) might be described as _t/ț_.
`exponent` | The word whose inflected forms are enumerated explicitly for this model. Inflected forms of other lexemes in this model are deduced by similarity.
