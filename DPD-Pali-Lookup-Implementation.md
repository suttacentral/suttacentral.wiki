# DPD Implementation

From https://github.com/digitalpalidictionary/dpd-db/tree/feature/db-relations/tbw/output

See https://github.com/digitalpalidictionary/dpd-db/tree/feature/db-relations/tbw for explaination

## Using JSON or API?

### JSON

As there is an error loading JSON ? I created the js file instead by hand.

- [ ] Can we modify the server config to allow JSON to be imported in the code?

Then 

```
import { dpd_deconstructor } from '../../files/dpd/dpd_deconstructor.js'
import { dpd_ebts } from '../../files/dpd/dpd_ebts.js' 
import { dpd_i2h } from '../../files/dpd/dpd_i2h.js' 
```

Could be used directly in `client/elements/lookups/sc-lookup-pli.js`

### DB

I have not used the arango database, but simply the json file from the link above. I don't know what is the best approach, loading js or feeding the data in the database and making request. I have not used much db in my programming life.

These json file could be fetched automatically from dpd repo when building Suttacentral for prod.

Also, if the DPD is implemented in the API, it would also serve in the defintion page https://suttacentral.net/define isn't it?

## To Do

### Important

- [x] Start with the **headword** (dhamma 1.1) before the part of speech (masc) because very often one inflected form is shared by two very different headwords.
- [ ] Make sure that the DPD lookup function is only triggered when English is ticked off in the preferences. **Use normal lookup for other language**
- [ ] With the whole dictionary contained in the footer section, you could **make any word in that section clickable**, which would perform another dictionary search. That will be useful for deconstructed compounds, components of words, roots, etc. Maybe forward and back arrows to move back and forth between new and old dict searches. 

### Secondary

- [ ] A future possibility is to include the **English to Pāḷi dictionary for reverse lookup**.
- [ ] Populate **definition page with DPD**: when you click on one of the headwords in the lookup definitions (so in the image above `mahantā` and `mahata` that it will take you to a definition page like [https://suttacentral.net/define/mahatā](https://suttacentral.net/define/mahat%C4%81).In the current version of the production site, as long as those words in the lookup have at least a definition in the NCPED, then at a minimum that will be shown on that definition page. I don't think the DPD definitions have been added to that definition page, but that should probably be part of this whole project.
- [ ] Add information about DPD in the info bubble of the bottom window
- [ ] Use different style for grammar (there is already a class). There is also a xr style ?
- [ ] Many word in the DPD are cut (sandhi) via the same root model, but there are variations sometimes. Do we want to cluster the entries by variation of the sandhi and then make the UI look better? The way it works now is the root analysis is presented (and repeated if similar) after each definition.

## Feature Discussion

- It would be a nice touch if the DPD headword and content followed the user preference for niggahīta ṃ or ṁ. It's probably quite easy to check the preference and ` .replace().`

> There is currently no user reference for this on SC. I believe the philosophy is to keep things as simple as possible. "Decisions not options" and all. But this is something Bhante @sujato needs to weigh in on.

## Pali Lookup function

> https://github.com/suttacentral/suttacentral/blob/main/client/elements/text/sc-text-bilara.js
> 
> line 1260
> 
> ```
>   _enablePaliLookup() {
>     if (!this.spansForWordsGenerated) {
>       this._putWordsIntoSpans('.root .text', 'word');
>     }
>     this._addWordSpanId('span.word');
>     setTimeout(() => {
>       this._addPaliLookupEvent('.root .text .word');
>     }, 0);
>   }
> ```
> 
> When Pali lookup is enabled, the event will be added to the span where the Pali word is located, and when clicked, a Pali definition search will be performed.

## lookupWord(word) description

    BEHAVIOUR
    take the word variable and search for that in dpd_i2h.json
    	if it return a list of headwords
    		look up each headword in the list in dpd_ebts.json
    			add the result to html_string
    lookup the word in  dpd_deconstructor.json
    	if it returns any results
    		 add the result to html_string
    display the html

This is a more elaborate in the suttacentral website as it use the function _toHTML with different styling for the string (grammar, meaning, base, etc)