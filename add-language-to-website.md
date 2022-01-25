Here's what to do when adding a new language to SC.

## in suttacentral/client

- If language must have three-letter ISO, add it to the list in `sc-menu-language-base.css`. (This shrinks the size of ISO codes to fit the pills; we should probably refactor this to use `calc`, then the list is not needed.)
- add ISO to `sc-page-selector.js`
- if non-latin script, add to `sc-typography-i18n-styles.js` and `sc-font-styles.js`.
- Make sure font is included!

## in sc-data/structure

- add to `language.json`.

