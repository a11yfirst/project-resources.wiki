## Test Procedures for Plugins

### Link Plugin

The functionality for this plugin resides mainly in the Link dialog, invoked by selecting the `Link` button in the second row of the toolbar.

#### Testing domain within the `Link` dialog

* There are three tabs in the dialog.
* Only the functionality provided by the `Link` tab needs to be tested.
* The `Target` and `Advanced` tabs can be ignored.

#### Test Conditions for Link Type URL
|Display text | URL | User action | System response & message | Result from dismissing warning dialog |
|------------ | --- | ----------- | ----------------------- | ------------ | -------------- |
|empty        |empty| Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link'| Focus -> Display Text |
|empty      on-empty| Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link'| Focus -> Display Text |
|non-empty    |empty| Select `OK` | Warning dialog with `OK` button; 'Please type the URL for the link'| Focus -> URL |




#### Adding a link
1. Position cursor within paragraph (no selection) and select Link button
   * Focus should be placed within `Display Text` textbox
   * State: Link Type: `URL` (the default); `Display Text` and `URL` are both empty
   * Select `OK` -> Warning dialog (WD) prompts with 'Please type the display text for the link'; when
     WD is dismissed, focus is placed within the `Display Text` textbox
   * Add display text and select `OK` -> Warning dialog (WD) prompts with 'Please type the link URL';
     when WD is dismissed, focus is placed with in `URL` textbox.
  