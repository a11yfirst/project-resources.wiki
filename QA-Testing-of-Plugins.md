## Test Procedures for Plugins

### Link Plugin

The functionality for this plugin resides mainly in the Link dialog, invoked by selecting the `Link` button in the second row of the toolbar.

#### Testing domain within the `Link` dialog

* There are three tabs in the dialog.
* Only the functionality provided by the `Link` tab needs to be tested.
* The `Target` and `Advanced` tabs can be ignored.
* Within the `Link` tab, the user can select one of three `Link Type` options. All three need to be tested.

#### URL Link Type: Test Conditions
| Display Text | URL               | User action | System response & message | User action | System response |
| ------------ | ----------------- | ----------- | ------------------------- | ----------- | -------------- |
| *empty*      | *empty* | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| *empty*      | test.org | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| test         | *empty* | Select `OK` | Warning dialog with `OK` button; 'Please type the URL for the link' | Dismiss dialog with `OK` | Focus: URL |
| test.org     | test.org | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the URL is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `Cancel` | Focus: Display Text |
| test.org     | test.org | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the URL is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `OK` | Link is inserted in document |
| test         | test.org | Select `OK` | Link is inserted in document | n/a | n/a |

#### E-mail Link Type: Test Conditions
| Display Text | E-Mail Address | User action | System response & message | User action | System response |
| ------------ | -------------- | ----------- | ------------------------- | ----------- | -------------- |
| *empty*     | *empty* | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| *empty*    | test.org | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| test        | *empty* | Select `OK` | Warning dialog with `OK` button; 'Please type the e-mail address for the link' | Dismiss dialog with `OK` | Focus: URL |
| someone@test.org   | someone@test.org | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the e-mail address is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `Cancel` | Focus: Display Text |
| someone@test.org   | someone@test.org | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the email address is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `OK` | Link is inserted in document |
| test       | someone@test.org | Select `OK` | Link is inserted in document | n/a | n/a |


#### Adding a link
1. Position cursor within paragraph (no selection) and select Link button
   * Focus should be placed within `Display Text` textbox
   * State: Link Type: `URL` (the default); `Display Text` and `URL` are both empty
   * Select `OK` -> Warning dialog (WD) prompts with 'Please type the display text for the link'; when
     WD is dismissed, focus is placed within the `Display Text` textbox
   * Add display text and select `OK` -> Warning dialog (WD) prompts with 'Please type the link URL';
     when WD is dismissed, focus is placed with in `URL` textbox.
  