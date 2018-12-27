Stores information about uploaded OCR batches.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`sourceId` | Source of the OCR data. Matches [`Source.id`](#the-source-table).
`userId` | Person uploading the data. Matches [`User.id`](#the-user-table).
`fileName` <br> `fileSize` | Information about the original file.
`status` | Initially _started_, then updated to _done_ if the upload completes normally.
`startedAt` | Date/time at the beginning of the upload
`lastModified` | Date/time upon completion.
