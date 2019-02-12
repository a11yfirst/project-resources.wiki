## A11yFirst CKEditor Plug-in Submission Issues
1. CSS/Skin changes
    * Will no longer have our own `a11yfirst` skin, but instead will require that
      implementers load our `a11yfirst.css` file from the HTML page that includes
      the CKEditor instance.
    * Need to determine how to update `a11yfirst.css`
        * For existing classes
        * Adding new classes

1. `separator.js` in `a11ystylescombo`
   * Additional functionality to existing componenents

1. `override.js` in `a11yheading`
   * Issue resolved by CKSource updates to `button/plugin.js` code