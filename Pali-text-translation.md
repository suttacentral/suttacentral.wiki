Here are some notes for an upcoming Pali text translation project. Just scrappy ideas for now!

## commentaries

### match canon and comm

The VRI commentarial texts already include PTS references, so that's good. But we have to consider how to match them with the MS Pali texts. 

It would be good to match the specific commentarial passage with the relevant sutta passage.

We can do that with segment matching. Maybe make a new parallels-style file, just give key-value to sort commentary and root?

There are many irregularities, so it'll be hard to program it. Most likely, get translators to add connections as they go. So maybe add an interface on Bilara where they can click and add text segment to match up?

One problem we'll have to deal with: do we indicate start point or range? Often glosses are just a word or phrase, so just one segment. Often, however, they are paragraphs or even long passages. Should we try to indicate the entire range of text over which the gloss applies? That would probably be a lot of extra work.

Maybe best to just indicate the start point. 

Right, let's look at an example.

Root:

```
  "dn2:1.2": "ekaṁ samayaṁ bhagavā rājagahe viharati jīvakassa komārabhaccassa ambavane mahatā bhikkhusaṅghena saddhiṁ aḍḍhateḷasehi bhikkhusatehi. ",
```

Translation:

```
 "dn2:1.2": "At one time the Buddha was staying near Rājagaha in the Mango Grove of Jīvaka Komārabhacca, together with a large Saṅgha of 1,250 mendicants. ",
```

Comm:

```
  "dn2-a:150.2": "Tatrāyaṁ apubbapadavaṇṇanā—**rājagahe**ti evaṁnāmake nagare.",
```

In this case we have many comm segments for one root. We can do something like:

```
  "dn2-a:150.2": "dn2:1.2",
```

And adding the other comments on this segment:

```
  "dn2-a:150.2": "dn2:1.2",
  "dn2-a:150.7": "dn2:1.2",
  "dn2-a:150.11": "dn2:1.2",
  "dn2-a:150.26": "dn2:1.2",
```

Anyway something like that. Best go *from* comm *to* root. This is historically more sensible, as the comm presupposes the root, not the other way around; and also practically, the comm translators will indicate the root passage.

There'll need to be a UI. Perhaps a button or field, "Add root cross-reference". There, paste in the segment from the root. Not sure if there's an easier way than just copying them out of Bilara. Maybe we can add a "click to copy" for the references in Bilara.

## essays

I'd like to set up a github pages website where translators can add notes, articles, or whatever that go beyond the basic note facility of Bilara.

Essentially each essay would be an extended comment on a segment, passage, or whole project. Translators can add as many as they like, using the same permissions as they already have for Bilara.

Essays are in Markdown.

The tricky bit will be adding the essay link to the Bilara notes. We could just throw in the URL, but that would be brittle, and not great for print. Maybe make a dedicated syntax, say `{{essay_sujato}}`. (Specify author because people might want to cross-reference). The essay itself has the URL of the relevant segment.

So for such a segment:

```
"mn1:1.2": "At one time the Buddha was staying near Ukkaṭṭhā, in the Subhaga Forest at the root of a magnificent sal tree. ",
```

In the comment field we put:

```
"mn1:1.2": "The location is uncertain. See {{essay_sujato}}.",
```

Then we make an essay with filename `mn1:1.2.md` located at `essay/sujato/mn1:1.2`.

- Will we want to support multiple essays on the same segment?

On display, the reference is transformed to a link:

```
<span class='comment'>The location is uncertain. See <a href='essay/sujato/mn1:1.2'>essay</a>.</span>
```

For book publishing, the translator might want to include essays as appendices. So in LaTeX we might have something like:

```
\footnote{The location is uncertain. See Appendix A.}
```

## 