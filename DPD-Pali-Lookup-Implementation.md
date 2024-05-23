# DPD Implementation

From https://github.com/digitalpalidictionary/dpd-db/tree/feature/db-relations/tbw/output

See https://github.com/digitalpalidictionary/dpd-db/tree/feature/db-relations/tbw for explaination

## Using JSON 

Currently, sc-data repo has a dpd directory for placing related files:

https://github.com/suttacentral/sc-data/tree/main/dpd

The data here is converted and used to import into the database.

## To Do

### Important

- [ ] bold tags are currently being displayed instead of rendered (To be tested, works well on chrome at 23 may 2024)
- [ ] Add information about DPD in the info bubble of the bottom windo. The information in the help needs to be updated with Source: Digital Pāḷi Dictionary https://digitalpalidictionary.github.io/

### Secondary

- [ ] With the whole dictionary contained in the footer section, you could **make any word in that section clickable**, which would perform another dictionary search. That will be useful for deconstructed compounds, components of words, roots, etc. Maybe forward and back arrows to move back and forth between new and old dict searches. 
- [ ] A future possibility is to include the **English to Pāḷi dictionary for reverse lookup**.
- [ ] Populate **definition page with DPD**: when you click on one of the headwords in the lookup definitions that it will take you to a definition page like [https://suttacentral.net/define/mahatā](https://suttacentral.net/define/mahat%C4%81)
- [ ] Use different style for grammar (there is already a class). There is also a xr style ?
- [ ] Many word in the DPD are cut (sandhi) via the same root model, but there are variations sometimes. Do we want to cluster the entries by variation of the sandhi and then make the UI look better? The way it works now is the root analysis is presented (and repeated if similar) after each definition.

### Completed

- [x] Start with the **headword** (dhamma 1.1) before the part of speech (masc) because very often one inflected form is shared by two very different headwords.
- [x] Make sure that the DPD lookup function is only triggered when English is ticked off in the preferences. **Use normal lookup for other language**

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