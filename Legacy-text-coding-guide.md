
- [Basic structure templates](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#basic-structure-templates)
- [Sutta IDs](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#sutta-ids)
- [Body elements and classes](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#body-elements-and-classes)
- [Attribute order](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#attribute-order)
- [Punctuation](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#punctuation)
- [Other Notes](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#other-notes)

## Basic structure templates

> **NOTE:** The templates given in this section are currently subject to amendment in relation to [a proposal for developing Adaptive views](https://github.com/suttacentral/suttacentral/issues/1600)

There are three main kinds sutta you'll encounter:

* a simple sutta, eg. an10.219;
* a "baked" range-sutta that contains several suttas (often highly abbreviated), but is taken as one whole sutta. eg. sn12.72-81.
* a "debaked" range-sutta in which several suttas have been grouped together in one text, but the individual suttas can stand independently and are marked up individually by being wrapped in `<article>` and given a `.sutta-title` in their heading tags, eg. an1.21-30.

More on SC's HTML guiding principles can be found on its [dedicated wiki page](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles), but the expandable boxes below give the basic structural templates used for these different types of suttas.

<details>
 <summary><b>Single sutta template</b></summary>


```html
<!DOCTYPE html>
<html>
<head>
  <meta charset='UTF-8'>
  <meta name='author' content='Bhikkhu Sujato'>
  <title></title>
</head>
<body>
  <article id='an4.4' lang='en'>
    <header>
	<ul>
          <li class='nikaya'>Numbered Discourses</li>
          <li class='nipata'>The Book of the Fours</li>
          <li class='pannasaka'>The First Fifty</li>
          <li class='vagga'>At Bhaṇḍagāma</li>
	</ul>
      <h1 class='sutta-title'>4.4. Maimed (2)</h1>
    </header>
    <p> … </p>
    <footer>
      <p>…</p>
    </footer>
  </article>
</body>
</html>
```

</details>


<details>
 <summary><b>Baked range-sutta template</b></summary>


```html
<!DOCTYPE html>
<html>
<head>
  <meta charset='UTF-8'>
  <meta name='author' content='Bhikkhu Sujato'>
  <title></title>
</head>
<body>
  <article class='range' id='an2.230-279' lang='en'>
    <header>
	<ul>
          <li class='nikaya'>Numbered Discourses</li>
          <li class='nipata'>The Book of the Twos</li>
	  <li class='vagga'>Abbreviated Texts Beginning with the Unskillful</li>
	</ul>
      <h1 class='range-title'>2.230-279</h1>
    </header>
    <p> … </p>
    <footer>
      <p>…</p>
    </footer>
  </article>
</body>
</html>
```

</details>


<details>
 <summary><b>Debaked range-sutta template</b></summary>


```html
<!DOCTYPE html>
<html>
<head>
  <meta charset='UTF-8'>
  <meta name='author' content='Bhikkhu Sujato'>
  <title></title>
</head>
<body>
  <section class='range' id='an1.21-30' lang='en'>
    <header>
	<ul>
          <li class='nikaya'>Numbered Discourses</li>
          <li class='nipata'>The Book of the Ones</li>
	  <li class='vagga'>Useless</li>
	</ul>
      <h1 class='range-title'>1.21–30. Useless</h1>
    </header>
    <article id='an1.21'>
      <h2 class='sutta-title'>1.21</h2>
      <p>…</p>
    </article>
    <article id='an1.22'>
      <h2 class='sutta-title'>1.22</h2>
      <p>…</p>
    </article>
    <footer>
      <p>…</p>
    </footer>
  </section>
</body>
</html>
```

</details>

## Sutta IDs

It is essential that sutta IDs and file names correspond to [SuttaCentral's numbering system](https://suttacentral.net/numbering). Some translations may have been translated from sources that have some variations in numbering, so where necessary it is important to align them with SuttaCentral in order for the texts to match correctly.

For example, on the Access to Insight website Thanissaro Bhikkhu's translation of the _Kodhana Sutta_ is listed as AN 7.60, however, on SuttaCentral it is listed as AN 7.64.

## Body elements and classes

### Common elements & classes

The below gives an example of the types of elements and classes often used when marking up the main text of a sutta. It shows:

- the stock phrase "Thus have I heard" is wrapped with `<span class='evam'>`
- verses are wrapped in `<blockquote class='gatha'>`
- speakers in a text are wrapped in `<span class='speaker'>`
- `<footer>` is used to contain any meta information about the translation. This is an unstructured field, however at the minimum it should give the translator's name/alias wrapped in `<span class='author'>` and a publication year wrapped in `<span class='publication-date'>`. It should also include license details.

### Paragraph references

If the original text contains paragraph references, keep them. Such references must take the form:

```
<a class='ref foo' id='foo123' href='#foo123'>Foo 123</a>
```

Where:

- `<a>` defines a link
- Class `ref` defines a reference link.
- Special reference class defines the kind of reference, eg. `foo`. Use `sc` if no more meaningful number exists.
- ID has the same name as the special reference. Never use bare numerical IDs!
- The href creates a bookmark, it allows users to create a link to that reference.
- The text inside the link has a "presentation" form of the ID.

Watch out for:

- Don't use non-standard numerals (Thai, Chinese …) in IDs. 
- Don’t leave a space after or between reference tags.
- Prefer to name references after pre-existing systems, such as `pts-cs`, `nya`, etc. See if you can determine what the translator based their numbers on.
- If using a unique system, add the details to `paragraphs.json`.
- If adding authors, prefer four-letter abbreviations.
- If referring to Pali Text Society editions, it is imperative to determine whether it is the Pali source (`pts-vp-pli`), a translation (`pts-vp-en`), or, in the case of the Vinaya or DN, the section number (`pts-cs`).
- Never use Roman numerals for volumes. After all, what did the Romans ever do for us?

<details>
 <summary>EXAMPLE FROM SN4.13</summary>

```html
…
<p><a class='ref sc' id='sc1' href='#sc1'>SC 1</a><span class='evam'>Thus have I heard</span>. On 
one occasion the Blessed One was dwelling at Rajagaha in the Maddakucchi Deer 
Park. Now on that occasion the Blessed One’s foot had been cut by a stone 
splinter. Severe pains assailed the Blessed One—bodily feelings that were 
painful, racking, sharp, piercing, harrowing, disagreeable. But the Blessed One
endured them, mindful and clearly comprehending, without becoming distressed. 
Then the Blessed One had his outer robe folded in four, and he lay down on his 
right side in the lion posture with one leg overlapping the other, mindful and 
clearly comprehending.</p>
<p><a class='ref sc' id='sc2' href='#sc2'>SC 2</a>Then Mara the Evil One approached the Blessed One 
and addressed him in verse:</p>
<blockquote class='gatha'>
<p><a class='ref sc' id='sc3' href='#sc3'>SC 3</a>“Do you lie down in a daze or drunk on 
poetry?<br>
Don’t you have sufficient goals to meet?<br>
Alone in a secluded lodging<br>
Why do you sleep with a drowsy face?”</p>
</blockquote>
<p class='speaker'>The Blessed One:</p>
<blockquote class='gatha'>
<p><a class='ref sc' id='sc4' href='#sc4'>SC 4</a>“I do not lie in a daze or drunk on poetry;<br>
Having reached the goal, I am rid of sorrow.<br>
Alone in a secluded lodging<br>
I lie down full of compassion for all beings.</p>
<p><a class='ref sc' id='sc5' href='#sc5'>SC 5</a> “Even those with a dart stuck in the breast<br>
Piercing their heart moment by moment—<br>
Even these here, stricken, get to sleep; <a class='ref pts-vp-pli' 
id='pts-vp-pli1.111' href='#pts-vp-pli1.111'>PTS vp Pali 1.111</a>
So why should I not get to sleep<br>
When my dart has been drawn out?</p>
<p><a class='ref sc' id='sc6' href='#sc6'>SC 6</a>“I do not lie awake in dread,<br>
Nor am I afraid to sleep.<br>
The nights and days do not afflict me,<br>
I see for myself no decline in the world.<br>
Therefore I can sleep in peace,<br>
Full of compassion for all beings.”</p>
</blockquote>
<p>Then Mara the Evil One … disappeared right there.</p>
<footer>
<p>© Bhikkhu Bodhi, <cite class='book' translate='no'>The Connected Discourses 
of the Buddha</cite> (Wisdom Publications, <span 
class='publication-date'>2000</p>)</p>
<p>This excerpt from <cite class='book' translate='no'>The Connected Discourses 
of the Buddha</cite> by <a 
href='http://www.wisdompubs.org/author/bhikkhu-bodhi'><span 
class='author'>Bhikkhu Bodhi</span></a> is licensed under a <a 
href='http://creativecommons.org/licenses/by-nc-nd/3.0/deed.en_US' 
rel='license'>Creative Commons Attribution-NonCommercial-NoDerivs 3.0 Unported 
License</a>.</p>
<p>Based on the work <a 
href='http://www.wisdompubs.org/book/connected-discourses-buddha'><cite 
class='book' translate='no'>Connected Discourses of the Buddha</cite></a> at 
Wisdom Publications.</p>
<p>Permissions beyond the scope of this license may be available at <a 
href='http://www.wisdompubs.org/terms-use'>Wisdom Publications</a>.</p>
<p>Prepared for SuttaCentral by <span class='editor'>Blake Walsh</span>.</p>
</footer>
…
```

</details>



### `.add`

The `add` class is used to style notes and clarifications a translator has added to a text.

<details>
 <summary>Examples from SN 35.56 & MN 95</summary>


```html
<p><a class='ref sc' id='sc1' href='#sc1'>SC 1</a>… “Venerable sir, how should one know, how should one see, for the taints to be abandoned?… for the taints to be uprooted?… for the underlying tendencies to be abandoned?… for the underlying tendencies to be uprooted?”</p>
<p><a class='ref sc' id='sc2' href='#sc2'>SC 2</a>“Bhikkhu, when one knows and sees the eye as nonself, the underlying tendencies are uprooted. When one knows and sees forms as nonself … <span class='add'>all as above</span> … When one knows and sees thus, bhikkhu, the underlying tendencies are uprooted.”</p>
```

In the following example the `add` class has been used to replace square brackets the translator has used to mark a clarifying addition they've made.

```html
<p><a class='ref sc' id='sc54' href='#sc54'>SC 54</a>“But what, Master Gotama, is most helpful for paying respect? We ask Master Gotama about the thing most helpful for paying respect.”</p>
<p><<a class='ref sc' id='sc55' href='#sc55'>SC 55</a>“Visiting is most helpful for paying respect, Bhāradvāja. If one does not visit <span class='add'>a teacher</span>, one will not pay respect to him; but because one visits <span class='add'>a teacher</span>, one pays respect to him. That is why visiting is most helpful for paying respect.”</p>
```




</details>




### The `lang` attribute

Untranslated words (most typically Pali, or Sanskrit root language words) are wrapped in `<i lang='pli'
translate='no'>` (the value of the `lang` attribute will use the [iso-639-3 code](https://www.wikiwand.com/en/ISO_639:a) for the relevant root language eg. `san`, and the 639-1 code for non-root languages in most cases)

<details>
 <summary>Example from DN 29</summary>

```html
<p>Firstly, Cunda, when a brother, aloof from sensuous appetites, aloof from 
evil ideas, enters into and abides in the First <i lang='pli'
translate='no'>Jhāna</i>, wherein there is initiative and sustained thought
which is born of solitude and is full of zest and ease.</p>
<p>Secondly, when suppressing initiative and sustained thought, he enters into 
and abides in the Second <i lang='pli' translate='no'>Jhāna</i>, which is 
self-evoked, born of concentration, full of zest and ease, in that, set free 
from initial and sustained thought, the mind grows calm and sure, dwelling on 
high.</p>
<p>Thirdly, when a brother, no longer fired with zest, abides calmly 
contemplative, while mindful and self-possessed he feels in his body that ease 
where of Ariyans declare: ‘He that is calmly contemplative and aware, he 
dwelleth at ease,’ so does he enter into and abide in the Third <i lang='pli' 
translate='no'>Jhāna</i>.</p>
<p>Fourthly, by putting aside ease and by putting aside malaise, by the passing 
away of the joy and the sorrow he used to feel, he enters into and abides in 
the Fourth <i lang='pli' translate='no'>Jhāna</i>, rapture of utter purity of 
mindfulness and equanimity, wherein neither ease is felt nor any ill.</p>
<p>These four modes of being addicted and devoted to pleasure, Cunda, conduce 
to utter unworldliness, to passionlessness, to cessation, to peace, to insight, 
to enlightenment, to Nibbāna.</p>
<p>If then it happen, Cunda, that wanderers teaching other doctrines should 
declare: ‘The Sakyan recluses live addicted and devoted to these four modes 
of pleasure, to them ye should answer: ‘Yea.’
```

</details>



For more examples, browse through [SuttaCentral’s 65,000+ legacy text files](https://github.com/suttacentral/sc-data/tree/html-clean5/html_text).


### Publication Date

As much as possible we try to include a publication year in the footer of each text within `<span class='publication-date'>` tags. If the publication year is available for a text, or can easily be discovered, please include it. 

<details>
 <summary>Example from AN 3.99</summary>

```html
<footer>
<p>©<span class='publication-date'>1998</span> <span class='author'>Thanissaro Bhikkhu</span>. The text of this page ("Lonaphala Sutta: The Salt Crystal", by Thanissaro Bhikkhu) is licensed under a Creative Commons Attribution-NonCommercial 4.0 International License. To view a copy of the license, visit http://creativecommons.org/licenses/by-nc/4.0/. Documents linked from this page may be subject to other restrictions. Transcribed from a file provided by the translator. Last revised for Access to Insight on 30 November 2013.</p>
<p>Retrieved from http://www.accesstoinsight.org/tipitaka/an/an03/an03.099.than.html</p>
<p>Prepared for SuttaCentral by <span class='editor'>Blake Walsh</span>.</p>
</footer>
```
</details>

### Element and class list

The following is a list of HTML elements and classes used to code suttas for SuttaCentral. It has been generated from markup of English legacy sutta files. To minimize duplication the elements given in the above structural templates, some infrequently used elements, and anomalous examples have been removed.

For descriptions of SuttaCentral’s different classes see [this test page](https://suttacentral.net/zz3/zz/test).

<details>
 <summary>Elements & classes</summary>

```html
<abbr>
<address>
<a class='…' id='…'>
<a href='…'>
<a id='1' href='#toc'>
<a id='1-7' href='#toc'>
<a rel='license' href='…'>
<blockquote class='gatha'>
<blockquote class='uddanagatha'>


<b>
<cite class='book' translate='no'>
<h3 class='add'>
<h3>
<h4>
<hr>
<i lang='pli' translate='no'>
<i>
<li>
<ol start='2'>
<ol type='A'>
<ol>
<p class='add'>
<p class='endbook'>
<p class='endsection'>
<p class='endsutta'>
<p class='endvagga'>
<p class='end'>
<p class='namo'>
<p class='subheading'>
<p class='vagga'>
<p lang='pli' translate='no'>
<p>
<span class='add'>
<span class='author'>
<span class='editor'>
<span class='evam'>
<span class='pe'>
<span class='publication-date'>
<span class='roman-numerals'>
<span class='speaker'>
<strong>
<table class='text-table'>
<td>
<title>
<tr>
<ul>
```

</details>

## Attribute order

With the aim of maintaining markup that’s easy to read and batch manipulate [Code Guide's recommended attribute order](https://codeguide.co/#html-attribute-order) has been adopted:

- class
- id, name
- data-*
- src, for, type, href, value
- title, alt
- role, aria-*

## Punctuation

SuttaCentral cares about typography and using correct punctuation is part of that ([further reading for the keen](https://alistapart.com/article/typography/)).

The grammatical conventions of the relevant languages will have to be checked and [Wikipedia's page on punctuation](https://en.wikipedia.org/wiki/punctuation) is often a good place to start.

Some common things to watch for:

- **Ellipses (`…`)** - The ellipse character ought to be used rather than three dots (`...`).
- **Apostrophes and quote marks** - Straight single (`'`) and double (`"`) quote marks should be replaced with curved or angular quote marks appropriate for the language.
- Use dashes correctly. No dash takes a space on either side. Use per language varies somewhat, but this is the SC standard for English & Pali. Only do it differently if you are sure your language uses different conventions.
   - Hyphen (-) joins usually-separated words.
   - en dash (–) spans a range, usually of numbers: 22–27.
   - em dash (—) sets apart a clause of a sentence—like this—to articulate and avoid ambiguity.

## Other Notes

- SC uses single quotes (`'`) for attributes across all its HTML.
- Never set headings or anything else in UPPERCASE. Use Capital Case.
- All texts must be processed with HTML Tidy before publication, and must display zero errors or warnings. (except for empty title tags)
- Always set text with one line per block element. Never insert extra new lines.