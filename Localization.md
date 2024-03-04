Pages and elements of the website can be localized by creating new bilara `site/`documents to contain the text segments and then calling those segments in a template.

For `LitLocalized(LitElement)`

make sure there is at least this much in the constructor
```
constructor() {
    super();
    this.localizedStringsPath = '/localization/elements/<base>';
  }
```
replacing `<base>` with the base of the translation file name. For example if the file name is `interface_root-en-site.json` you would replace it with `interface`

For development, you can find the bilara file here: `/home/learning/suttacentral/client/localization/elements/<base>_en.json`. 