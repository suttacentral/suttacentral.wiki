# DPD Implementation

## To Do

- [x] Start with the **headword** (dhamma 1.1) before the part of speech (masc) because very often one inflected form is shared by two very different headwords.
- [ ] With the whole dictionary contained in the footer section, you could **make any word in that section clickable**, which would perform another dictionary search. That will be useful for deconstructed compounds, components of words, roots, etc. Maybe forward and back arrows to move back and forth between new and old dict searches.
- [ ] A future possibility is to include the **English to Pāḷi dictionary for reverse lookup**.
- [ ] Populate **definition page with DPD**: when you click on one of the headwords in the lookup definitions (so in the image above `mahantā` and `mahata` that it will take you to a definition page like [https://suttacentral.net/define/mahatā](https://suttacentral.net/define/mahat%C4%81).In the current version of the production site, as long as those words in the lookup have at least a definition in the NCPED, then at a minimum that will be shown on that definition page. I don't think the DPD definitions have been added to that definition page, but that should probably be part of this whole project.
- [ ] Add information about DPD in the info bubble of the bottom window

## Feature Discussion

- It would be a nice touch if the DPD headword and content followed the user preference for niggahīta ṃ or ṁ. It's probably quite easy to check the preference and ` .replace().`

> There is currently no user reference for this on SC. I believe the philosophy is to keep things as simple as possible. "Decisions not options" and all. But this is something Bhante @sujato needs to weigh in on.
