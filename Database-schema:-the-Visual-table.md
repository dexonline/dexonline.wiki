Contains information about definition images, for example [chitară](https://dexonline.ro/definitie/chitar%C4%83) or [garf](https://dexonline.ro/definitie/garf). Images are stored on the static server in the `/img/visual` folder (thumbnails in `/img/visual/thumb`).

Column | Description
------ | -----------
`id` | Unique numeric ID.
`path` | Image path relative to visual folder.
`width` | Image width.
`height` | Image height.
`entryId` | The entry to which the image corresponds.
`userId` | The ID of the user that has uploaded the image.
`revised` | A boolean value to show whether the image has been tagged. If true, then it is ready for display on the corresponding definition page.

