The functionality for this plugin resides mainly in the Link dialog, invoked by selecting the `Link` button in the second row of the toolbar.

## Testing domain within the Image Properties dialog

* Image Type
* Accessible Description

### Conditions, Actions & Responses Matrix

| Image Type | Text Alt. | Incl. long desc. | Location of long desc. | User action | System response & message | User action | System response |
| ---------- | --------- | ---------------- | ---------------------- | ----------- | ------------------------- | ----------- | --------------- |
| Simple/Complex     | *empty*   | n/a              | n/a                    | Select `OK` | Warning dialog with `OK` button; 'Please type the text alternative for the image' | Select `OK`    | Focus: Text Alternative |
| Simple/Complex     | length > 100   | n/a              | n/a                    | Select `OK` | Confirm dialog with `OK` and `Cancel` buttons; 'Text alternative is `n` characters, which is longer than the recommended maximum length of 100 characters. Are you sure you want to continue?' | Select `OK`    | Insert image into page |
| Simple/Complex     | length > 100   | n/a              | n/a                    | Select `OK` | Confirm dialog with `OK` and `Cancel` buttons; 'Text alternative is `n` characters, which is longer than the recommended maximum length of 100 characters. Are you sure you want to continue?' | Select `Cancel`    | Focus: Text Alternative |
| Simple/Complex     | text alternative contains a file extension (e.g. .tif, .gif, .png...)   | n/a              | n/a                    | Select `OK` | Warning dialog with `OK` button; 'Please remove the filename with the extension '.XYZ' from the text alternative | Select `OK`    | Focus: Text Alternative |
| Simple/Complex     | text alternative starts with a specific word  (e.g. image, photo, spacer, separator..)   | n/a              | n/a                    | Select `OK` | Warning dialog with `OK` button; 'Please remove `word` from the text alternative' | Select `OK`    | Focus: Text Alternative |
| Simple/Complex     | text alternative ends with a specific word  (e.g. bytes)   | n/a              | n/a                    | Select `OK` | Warning dialog with `OK` button; 'Please don't include the size of the image in the text alternative' | Select `OK`    | Focus: Text Alternative |
| Complex    | flowchart of manufacturing process  | *not checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` and `Cancel` buttons; 'For accessibility reasons, a complex image must be accompanied by content within the document that provides a detailed description of the image. Are you sure you want to continue?' | Select `Cancel` | Focus: Document includes long description |
| Complex    | flowchart of manufacturing process  | *not checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` and `Cancel` buttons; 'For accessibility reasons, a complex image must be accompanied by content within the document that provides a detailed description of the image. Are you sure you want to continue?' | Select `OK` | Image is inserted without long description information |
| Complex    | flowchart of manufacturing process  | *checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` and `Cancel` buttons; 'For accessibility reasons, a complex image must be accompanied by information on the location of the long description within the document that provides a detailed description of the image. Are you sure you want to continue?' | Select `Cancel` | Focus: Before (radio button) |
| Complex    | flowchart of manufacturing process  | *checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` and `Cancel` buttons; 'For accessibility reasons, a complex image must be accompanied by information on the location of the long description within the document that provides a detailed description of the image. Are you sure you want to continue?' | Select `OK` | Image is inserted without long description information |

## Messages

| ID       | Message   |
| -------- | --------- |
| #1       | Please type the text alternative for the image |
| #2       | Text alternative is `n` characters, which is longer than the recommended maximum length of 100 characters. Are you sure you want to continue? |
| #3       | The text alternative should succinctly describe the image content. |
| #3a      | Please remove the filename with the extension `'.xyz'` from the text alternative. |
| #3b      | Please remove `word` from the text alternative. |
| #3c      | Please do not include the size of the image in the text alternative. |
