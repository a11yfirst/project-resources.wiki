## Test Procedures for Plugins

### Link Plugin

The functionality for this plugin resides mainly in the Link dialog, invoked by selecting the `Link` button in the second row of the toolbar.

#### Testing domain within the `Link` dialog

* There are three tabs in the dialog.
* We only need to test the functionality provided by the `Link` tab.
* The `Target` and `Advanced` tabs can be ignored.

#### Adding a link
1. Position cursor within paragraph (no selection) and select Link button
   * Focus should be placed within `Display Text` textbox
   * State: Link Type: `URL` (the default); `Display Text` and `URL` are both empty
   * Select `OK` -> Warning dialog (WD) prompts with 'Please type the display text for the link'; when
     WD is dismissed, focus is placed within the `Display Text` textbox
   * Add display text and select `OK` -> Warning dialog (WD) prompts with 'Please type the link URL';
     when WD is dismissed, focus is placed with in `URL` textbox.
  