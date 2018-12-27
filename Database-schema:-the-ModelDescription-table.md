For every model, this table shows the applicable inflections and the letter transformations needed to generate the inflected forms.

Column | Description
------ | -----------
`id` | Unique numeric ID
`modelId` | Matches `Model.id`.
`inflectionId` | Matches `Inflection.id`.
`variant` | 0-based counter where multiple variants are allowed for the same `inflectionId`. Matches `InflectedForm.variant`.
`applOrder` | When multiple letter transformations are necessary to obtain the inflected form from the base form, the order in which we apply the transforms is important, hence this field (0-based).
`recommended` | true if the resulting inflected form is still in use in current speech.
`transformId` | Matches `Transform.id`.
`accentShift` | Indicates where the accent falls in the inflected form: <br> 100 - Unknown accent shift. We don't know where the accent falls, because when we initially enumerated the paradigm for this model, either the base form or the inflected form did not include an accent. <br> 101 - No accent shift. The accent falls in the exact same place as it did in the base form. This indicates that the base form and the inflected form are identical up to, and including, the accented vowel. <br> other numbers - The accent falls on this vowel, counting from the right, 1-based.
`vowel` | Sometimes, due to morphological phenomena, the vowel at the position indicated by `accentShift` is not the correct vowel to bear accent. So in the model's exponent, the accented vowel may be the 3rd from the right, but in other lexemes of the same model, the accented vowel could be the 4th or 2nd from the right, due mainly to diphthongs. If the vowel at position `accentShift` differs from vowel, look one letter to the left or right for vowel and put the accent on it.
`hasApocope` | true if lexemes of this model can lose the final letter for this inflected form.

`Example:` Here is how to find the paradigm for `c'arte`, the exponent for `F117`:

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
