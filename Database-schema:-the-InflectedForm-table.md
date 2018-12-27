This table stores all the inflected forms for all the lexemes. All these forms are generated according to each lexeme's model type and number.

Column | Description
------ | -----------
`form` | The form, including an apostrophe (`'`) for the accent
`formNoAccent` <br> `formUtf8General` | Obtained from form by removing the apostrophe. Same rationale as for `Lexeme.formNoAccent` and `Lexeme.formUtf8General`.
`lexemeId` | Matches `Lexeme.id`
`inflectionId` | Matches `Inflection.id`
`variant` | 0-based counter for situations where multiple forms are accepted for the same inflection (e.g. `cântaserăm` / `cântasem`, both accepted for the past perfect, plural, 1st person).
`recommended` | true if the form is still in use in current speech. This corresponds to `ModelDescription.recommended`, but is cached on every `InflectedForm` for speed.
`apheresis` | true if this form was generated through apheresis (has lost the initial letter).
`apocope` | true if this form was generated through apocope (has lost the final letter).

`Example:` Here is a SQL query that lists the paradigm for "știucă":

```sql
select f.form, i.description, f.variant
  from Lexeme l
  join InflectedForm f on l.id = f.lexemeId
  join Inflection i on f.inflectionId = i.id
  where l.formNoAccent = 'știucă'
  order by i.rank, f.variant;
```
