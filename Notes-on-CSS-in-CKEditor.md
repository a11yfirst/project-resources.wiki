## 12 Sep 2017
Attempted to move the CSS modifications for `menubutton` currently in `skins/a11yfirst/menu.css` to more convenient locations, hoping to obviate the need for having a separate skin. Tried the following:

* the `HEAD` section of the `index.html` sample page
* plugin-specific stylesheet located in `plugins/a11yheading/styles` based on the documentation at [Plugin Stylesheets](https://docs.ckeditor.com/#!/guide/plugin_sdk_styles)

In both of these cases, the style modifications were not recognized by CKEditor.
