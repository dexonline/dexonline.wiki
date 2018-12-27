Stores definitions extracted from uploaded OCR batches. Once a `Definition` is created from an `OCR` record, the `OCR.status` field is set to _published_.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`lotId` | OCR lot containing this record. Matches [`OCRLot.id`](#the-ocrlot-table).
`sourceId` | Source of the OCR data (duplicates [`OCRLot.sourceId`](#the-ocrlot-table)).
`userId` | Person uploading the data (duplicates [`OCRLot.userId`](#the-ocrlot-table)).
`ocrText` | Definition text.
`status` | Initially raw, updated to published when an editor picks it up.
`editorId` | Editor user, either scheduled (when this field is preassigned) or occasional (when this field is NULL initially).
`definitionId` | Corresponding definition ID (NULL if not yet ported).
`dateAdded` <br> `dateModified` | timestamps for insert / last update.

