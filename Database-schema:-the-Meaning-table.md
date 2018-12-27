Meanings are hierarchical: there are main meanings which can have secondary meanings, tertiary meanings and so on. See [veni](https://dexonline.ro/definitie/veni/sinteza) for an example.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`parentId` | The ID of the parent meaning in the tree. 0 or NULL means that this meaning is a root.
`type` | Can be a (proper) meaning, an etymology, a usage example from literature, a comment or a diff from its parent meaning.
`displayOrder` | Display order of meanings within a tree. The order is computed across all the levels.
`breadcrumb` | Human-readable breadcrumbs, e.g. 1, 1.1, 1.2, 1.2.1, ...
`userId` | User adding the meaning.
`treeId` | Tree to which the meaning belongs.
`internalRep` | The meaning text.

