## Test Procedures for Plugins

### Link Plugin

The functionality for this plugin resides mainly in the Link dialog, invoked by selecting the `Link` button in the second row of the toolbar.

#### Testing domain within the `Link` dialog

* Of the three tabs in the dialog, only the `Link` tab functionality needs to be tested.
* Within the `Link` tab, all three of the options provided by the `Link Type` select box need to be tested.

#### Link Type: `URL`
* Invocation: Position cursor within paragraph (no selection) and select Link button
* Initial state: Focus is placed within `Display Text`; `Link Type` defaults to `URL`

##### Conditions, Actions & Responses Matrix

| Display Text | URL               | User action | System response & message | User action | System response |
| ------------ | ----------------- | ----------- | ------------------------- | ----------- | -------------- |
| *empty*      | *empty*           | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| *empty*      | test.org          | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| test         | *empty*           | Select `OK` | Warning dialog with `OK` button; 'Please type the URL for the link' | Dismiss dialog with `OK` | Focus: URL |
| test.org     | test.org          | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the URL is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `Cancel` | Focus: Display Text |
| test.org     | test.org          | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the URL is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `OK` | Link is inserted in document |
| test         | test.org          | Select `OK` | Link is inserted in document | n/a | n/a |

#### Link Type: E-mail
* Invocation: Position cursor within paragraph (no selection) and select Link button
* Initial state: Focus is placed within `Display Text`; select `E-mail` `Link Type`

##### Conditions, Actions & Responses Matrix

| Display Text   | E-Mail Address | User action | System response & message | User action | System response |
| -------------- | -------------- | ----------- | ------------------------- | ----------- | -------------- |
| *empty*        | *empty*        | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| *empty*        | `abc@test.org` | Select `OK` | Warning dialog with `OK` button; 'Please type the display text for the link' | Dismiss dialog with `OK` | Focus: Display Text |
| test           | *empty*        | Select `OK` | Warning dialog with `OK` button; 'Please type the e-mail address for the link' | Dismiss dialog with `OK` | Focus: URL |
| `abc@test.org` | `abc@test.org` | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the e-mail address is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `Cancel` | Focus: Display Text |
| `abc@test.org` | `abc@test.org` | Select `OK` | Confirmation dialog with `OK` and `Cancel` buttons; 'For accessibility reasons the email address is considered a poor choice as the display text for the link. Are you sure you want to continue?' | Select `OK` | Link is inserted in document |
| test           | `abc@test.org` | Select `OK` | Link is inserted in document | n/a | n/a |


#### Adding a link
1. Position cursor within paragraph (no selection) and select Link button
   * Focus should be placed within `Display Text` textbox
   * State: Link Type: `URL` (the default); `Display Text` and `URL` are both empty
   * Select `OK` -> Warning dialog (WD) prompts with 'Please type the display text for the link'; when
     WD is dismissed, focus is placed within the `Display Text` textbox
   * Add display text and select `OK` -> Warning dialog (WD) prompts with 'Please type the link URL';
     when WD is dismissed, focus is placed with in `URL` textbox.
  