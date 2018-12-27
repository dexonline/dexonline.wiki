__Note:__ The PHP class is [FlexModel.php](https://github.com/dexonline/dexonline/blob/master/phplib/models/FlexModel.php). The name `Model` is reserved by the Idiorm library.

This is the core of the inflection generator. The way we generate the inflected forms of each word is to group words into models. All the words having the same model are declensed the same way (in terms of letter transformations), for example _carte_ (_book_) and _parte_ (_part_). Some models group thousands of words, while some models only have one word (these are basically exceptions). For every model we chose an exponent word and we enumerated its inflected forms explicitly. Then we extracted a set of "transformations" that transform the base form into each inflected form. To generate the paradigm of another lexeme with the same model, we apply the same transforms.

`Example:` Model F117 has the exponent _c'arte_. The plural of _c'arte_ is _c'ărți_ (_books_). Hence, the transform list to generate the plural is:

* a -> ă
* t -> ț
* e -> i

Now if we label _p'arte_ with the same model, F117, we can find its plural form by applying the same transforms. The result is _p'ărți_ (_parts_).

Column | Description
------ | -----------
`flag` | Not really used now, we used it while we were building the database to allow admins to flag models with problems.
