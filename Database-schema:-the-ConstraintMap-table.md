For each restriction (as used in `Lexeme.restriction` and [documented here](https://wiki.dexonline.ro/wiki/Ghid_pentru_structurare#Pagina_de_editare_a_lexemului)), this table lists the forbidden inflected forms. For example, if an M lexeme (masculine noun) is tagged with the restriction S, then it will only generate singular forms, as shown by the query:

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

With the addition of the vocative case, we ran into situations where the model allows two forms (_copil_ -> _copilule_ and _copile_), but some lexemes only have one of these (_cal_ -> _calule_, but not _cale_). Hence, the `variant` field in `ConstraintMap` specifies the number of the forbidden variant (0-based). The special value -1 forbids all variants.

Column | Description
------ | -----------
`code` | A single-letter code, case-sensitive.
`inflectionId` | ID of an inflection that this code forbids; matches `Inflection.id`.
`variant` | Where a model generates multiple variants for the same `inflectionId`, this indicates which variant is forbidden. The special value -1 forbids all variants.
