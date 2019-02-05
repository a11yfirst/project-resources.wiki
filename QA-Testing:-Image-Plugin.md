The functionality for this plugin resides mainly in the Link dialog, invoked by selecting the `Link` button in the second row of the toolbar.

## Testing domain within the Image Properties dialog

* Image Type
* Accessible Description

### Conditions, Actions & Responses Matrix

| Condition                | User action | System response & message | User action | System response |
| --------- | ---------------- | ---------------------- | ----------- | ------------------------- | ----------- | --------------- |
| alt. text *empty*        | Select `OK` | Warning dialog with `OK` button / EMPTY msg         | Select `OK`    | Focus: Alternative Text |
| alt. text length > 100   | Select `OK` | Confirm dialog with `OK` and `Cancel` buttons / LENGTH msg | Select `OK`    | Insert image into page |
| alt. text length > 100   | Select `OK` | Confirm dialog with `OK` and `Cancel` buttons / LENGTH msg | Select `Cancel`    | Focus: Text Alternative |
| alt. text contains file ext. (e.g. .tif, .gif, .png...) | Select `OK` | Warning dialog with `OK` button / PREFIX + FILEEXT msgs | Select `OK`    | Focus: Text Alternative |
| alt. text starts with a redundant word  (e.g. image, photo, spacer, separator..) | Select `OK` | Warning dialog with `OK` button / PREFIX + WORD msgs | Select `OK`    | Focus: Text Alternative |
| alt. text ends with a size-related word  (e.g. bytes)   | n/a              | n/a                    | Select `OK` | Warning dialog with `OK` button / PREFIX + BYTES msgs | Select `OK`    | Focus: Text Alternative |
| flowchart of manufacturing process  | *not checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` and `Cancel` buttons / COMPLEX msg | Select `Cancel` | Focus: Document includes long description |
| Complex    | flowchart of manufacturing process  | *not checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` and `Cancel` buttons / COMPLEX msg | Select `OK` | Image is inserted without long description information |
| flowchart of manufacturing process  | *checked*    | *not specified*        | Select `OK` | Warning dialog with `OK` button / LOCATION msg | Select `OK` | Focus: Before (radio button) |

## Messages

| ID       | Message   |
| -------- | --------- |
| EMPTY    | Please type the text alternative for the image |
| LENGTH   | The text alternative is `n` characters, which is longer than the recommended maximum length of 100 characters. Are you sure you want to continue? |
| PREFIX   | The text alternative should succinctly describe the content of the image. |
| FILEEXT  | Please remove the filename with the extension `'.xyz'` from the text alternative. |
| WORD     | Please remove `'word'` from the text alternative. |
| BYTES    | Please do not include the size of the image in the text alternative. |
| COMPLEX  | A complex image must include a long description within the document. If there is no long description, the image type will be changed to 'Simple'. [Paragraph break] Are you sure you want to continue? |
| LOCATION | Please select the location of the long description within the document relative to the image. |
