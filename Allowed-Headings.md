## The scenarios for which decisions are needed

In this document, which details the varios scenarios we are accounting for in the new algorithm that includes a look-ahead feature, we will refer to headings by their variable names `prevHeading` and `nextHeading`.

### `prevHeading < nextHeading`

* Cursor is between `h3` and `h4`
  * Allowed: `h3, h4`

* Cursor is between `h3` and `h5`
  * Allowed: `h3, h4, h5`

### `prevHeading == nextHeading`

* Cursor is between `h4` and `h4`
  * Allowed: `h3, h4, h5`

### `prevHeading > nextHeading`

* Cursor is between `h4` and `h3`

* Cursor is between `h5` and `h3`