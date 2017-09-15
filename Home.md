This wiki contains resources for the A11yFirst project, including feature requirements, development resources, and implementation and deployment notes.

Please see the [design-resources wiki](https://github.com/a11yfirst/design-resources/wiki) for design-related specifications and resources.

## To Do
Updated: Fri 15 Sep 2017

### Plugin development tasks: NH
* a11yformat plugin: functionality issues, checkmarks, toggling, new menuitems, Help dialog

### Plugin development tasks: JG
* reintegrate Accessibility Checker
* a11yfirsthelp plugin

### Plugin development: nice to have
* a11yheading plugin: fix focus problem when menu is closed without selecting a menuitem (e.g. clicking on Heading button while menu is open)

### Other development tasks
* create version of editor that contains only the plugins required by our toolbar design
* refactor HTML sample files so there is only one config.js and one styles.css that they all can use
* provide sample HTML files for using A11yFirst plugin features: esp. Heading and Format
* change Tx tooltip to Remove Styles

## Completed tasks
* revert plugins-dev repository to Jun 22nd commit
* rename plugins: a11yformat, a11yheading, a11ystylescombo
* delete example files no longer needed
* update copyright messages: add year
* add justification buttons to toolbar
* add separator between [B I] and Tx buttons
* add menubutton CSS for opacity for disabled menuitems and checkmark styling
* a11yheading plugin: replaced "Remove format" label with "Normal text"
* added notes re. CSS constraints at [Plugins and CSS](https://github.com/a11yfirst/project-resources/wiki/Plugins-and-CSS)
* a11yheading plugin: modify label for Level 1 when oneLevel1 config. option is true
