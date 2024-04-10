Here's what to do when adding a new language to SC.

## in suttacentral/client

- If language must have three-letter ISO, add it to the list in `sc-menu-language-base-css.js`.
- add ISO to `sc-page-selector.js`
- if non-latin script, add to `sc-typography-i18n-styles.js` and `sc-font-styles.js`.
(This has to be done in several places in the file)
- Make sure font is included! (client/files/fonts/)

## in sc-data/structure

- add to `language.json`.

