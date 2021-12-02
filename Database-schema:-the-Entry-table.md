An `Entry` is a unit of meaning. It is a container for one or more lexemes, definitions, and meaning trees.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`description` | Free text, publicly visible.
`structuristId` <br> `structStatus` | Owner of the structuring effort for this entry and progress status.
`adult` | True if the entry deals with topics unsuitable for children. Used to hide ads on affected pages.
`multipleMains` | True if the entry has multiple main lexemes. Since the distinction between main lexemes and variants is important, we decided there should be a checkbox in the interface that the editor has to explicitly check when the situation arises.
`modUserId` | User making the change.