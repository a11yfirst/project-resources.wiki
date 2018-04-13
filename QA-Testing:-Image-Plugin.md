The functionality for this plugin resides mainly in the Link dialog, invoked by selecting the `Link` button in the second row of the toolbar.

## Testing domain within the Image Properties dialog

* Image Type
* Accessible Description

### Conditions, Actions & Responses Matrix

| Image Type | Text Alt. | Incl. long desc. | Location of long desc. | User action | System response & message | User action | System response |
| ---------- | --------- | ---------------- | ---------------------- | ----------- | ------------------------- | ----------- | --------------- |
| Simple     | *empty*   | n/a              | n/a                    | Select `OK` | Warning dialog with `OK` button; 'Please type the text alternative for the image' | Select `OK`    | Focus: Text Alternative |
| Complex    | flowchart of manufacturing process  | *not checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` and `Cancel` buttons; 'For accessibility reasons, a complex image must be accompanied by content within the document that provides a detailed description of the image. Are you sure you want to continue?' | Select `Cancel` | Focus: Document includes long description |