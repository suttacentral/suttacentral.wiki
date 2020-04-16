
- [Basic structure templates](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#basic-structure-templates)
- [Sutta IDs](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#sutta-ids)
- [Body elements and classes](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#body-elements-and-classes)
- [Attribute order](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#attribute-order)
- [Punctuation](https://github.com/suttacentral/suttacentral/wiki/Legacy-text-coding-guide-(working-draft)#punctuation)


## Basic structure templates

**Note:**
- SC uses single quotes (`'`) for attributes across all its HTML.
- "Baked" range-suttas are suttas that contain several suttas consolidated into an indivisible, single sutta, while "debaked" range-suttas contain suttas that can be meaningfully split into individual suttas. See the addendum for a list of debaked suttas.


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

[More on SC's HTML guiding principles](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles).

-----

As a rough explanation of when to use which template, there are three kinds text you'll encounter (identifiable by file name / id):

* a straightforward single sutta, eg. an10.219;
* a range-sutta (or "range sutta") in which several suttas have been grouped together in one text, but the individual suttas can stand independently and are marked up individually, being wrapped in `<article>` and given a `.sutta` in their heading tags, eg. an1.21-30 — within SuttaCentral these are known as "debaked" suttas; 
* a range-sutta that contains several suttas (often highly abbreviated), but is taken as one whole sutta. eg. sn12.72-81.

range-suttas (suttas) are not they same thing as vaggas (a structural division in the canon roughly equivalent to a chapter or section) and do not necessarily map perfectly onto vaggas (although in many cases do); eg. an5.257-263 is within the "Upasampadā Vagga" but is not the vagga itself.

The following is a full list of debaked range-suttas:

<details>
<summary><b>Debaked range-sutta list</b></summary>
an1.1-10<br>
an1.11-20<br>
an1.21-30<br>
an1.31-40<br>
an1.41-50<br>
an1.51-60<br>
an1.61-70<br>
an1.71-81<br>
an1.82-97<br>
an1.98-139<br>
an1.140-149<br>
an1.150-169<br>
an1.170-187<br>
an1.188-197<br>
an1.198-208<br>
an1.209-218<br>
an1.219-234<br>
an1.235-247<br>
an1.248-257<br>
an1.258-267<br>
an1.268-277<br>
an1.278-286<br>
an1.287-295<br>
an1.296-305<br>
an1.306-315<br>
an1.316-332<br>
an1.333-377<br>
an1.394-574<br>
an1.575-615<br>
an1.616-627<br>
an2.1-10<br>
an2.11-20<br>
an2.21-31<br>
an2.32-41<br>
an2.42-51<br>
an2.52-63<br>
an2.64-76<br>
an2.77-86<br>
an2.87-97<br>
an2.98-117<br>
an2.118-129<br>
an2.130-140<br>
an2.141-150<br>
an2.151-162<br>
an2.163-179<br>
an2.180-229<br>
an2.280-309<br>
an2.310-479<br>
an3.156-162<br>
an3.163-182<br>
an11.22-29<br>
sn12.83-92<br>
sn12.93-213<br>
sn23.23-33<br>
sn23.35-45<br>
sn33.11-15<br>
sn33.16-20<br>
sn33.51-54<br>
sn35.33-42<br>
sn35.43-51<br>
sn43.14-43<br>
sn45.104-108<br>
sn45.110-114<br>
sn45.116-120<br>
<br>

(Note: for the Anguttara ones and twos the above covers the whole nipata except an1.378-393 and an2.230-279)

</details>

For these suttas we use the range-sutta html template:

<details>
 <summary><b>Debaked sutta template</b></summary>


```html
<section id='an1.21-30' lang='en'>
<header>
<nav>
…
</nav>
<h1 class='vagga'>1.21–30. Useless</h1>
</header>
<article id='an1.21'>
<h2 class='sutta'>1.21</h2>
<p>…</p>
</article>
<article id='an1.22'>
<h2 class='sutta'>1.22</h2>
<p>…</p>
</article>
```

</details>


For any other vagga-/range-suttas we use the single sutta template:

<details>
 <summary><b>Single sutta template</b></summary>


```html
<article id='sn12.72-81' lang='en'>
<header>
<nav>
…
</nav>
<h1 class='sutta'>12.72–81. Birth, Etc.</h1>
</header>
<p> … </p>
<footer>
```

</details>



## Sutta IDs

It is essential that sutta IDs and file names correspond to [SuttaCentral's numbering system](https://suttacentral.net/numbering). Some translations may have been translated from sources that have some variations in numbering, so where necessary it is important to align them with SuttaCentral in order for the texts to match correctly.

For example, on the Access to Insight website Thanissaro Bhikkhu's translation of the _Kodhana Sutta_ is listed as AN 7.60, however, on SuttaCentral it is listed as AN 7.64.


## Body elements and classes

### Examples

<details>
 <summary><b>SN4.13 code excerpt: main</b></summary>

```html
…
<p><a class='sc' id='sc1'></a><span class='evam'>Thus have I heard</span>. On 
one occasion the Blessed One was dwelling at Rajagaha in the Maddakucchi Deer 
Park. Now on that occasion the Blessed One’s foot had been cut by a stone 
splinter. Severe pains assailed the Blessed One—bodily feelings that were 
painful, racking, sharp, piercing, harrowing, disagreeable. But the Blessed One 
endured them, mindful and clearly comprehending, without becoming distressed. 
Then the Blessed One had his outer robe folded in four, and he lay down on his 
right side in the lion posture with one leg overlapping the other, mindful and 
clearly comprehending.</p>
<p><a class='sc' id='sc2'></a>Then Mara the Evil One approached the Blessed One 
and addressed him in verse:</p>
<blockquote class='gatha'>
<p><a class='sc' id='sc3'></a> “Do you lie down in a daze or drunk on 
poetry?<br>
Don’t you have sufficient goals to meet?<br>
Alone in a secluded lodging<br>
Why do you sleep with a drowsy face?”</p>
</blockquote>
<p><span class='speaker'>The Blessed One:</span></p>
<blockquote class='gatha'>
<p><a class='sc' id='sc4'></a> “I do not lie in a daze or drunk on poetry;<br>
Having reached the goal, I am rid of sorrow.<br>
Alone in a secluded lodging<br>
I lie down full of compassion for all beings.</p>
<p><a class='sc' id='sc5'></a> “Even those with a dart stuck in the breast<br>
Piercing their heart moment by moment—<br>
Even these here, stricken, get to sleep; <a class='pts_pn' 
id='sn.i.111'></a><br>
So why should I not get to sleep<br>
When my dart has been drawn out?</p>
<p><a class='sc' id='sc6'></a> “I do not lie awake in dread,<br>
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
class='publication-date'>2000</span>)</p>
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


<details>
 <summary><b>SN35.56 & MN95 code excerpt: .add</b></summary>

```html
<p><a class='sc' id='sc1'></a>… “Venerable sir, how should one know, how 
should one see, for the taints to be abandoned?… for the taints to be 
uprooted?… for the underlying tendencies to be abandoned?… for the 
underlying tendencies to be uprooted?”</p>
<p><a class='sc' id='sc2'></a>“Bhikkhu, when one knows and sees the eye as 
nonself, the underlying tendencies are uprooted. When one knows and sees forms 
as nonself … <span class='add'>all as above</span> … When one knows and 
sees thus, bhikkhu, the underlying tendencies are uprooted.”</p>
```

In the following type of case, the `add` class is only applied if the translator has used
square brackets marking an addition they've made. This class replaces the brackets. 

```html
<p><a class='sc' id='sc54'></a>“But what, Master Gotama, is most helpful for 
paying respect? We ask Master Gotama about the thing most helpful for paying 
respect.”</p>
<p><a class='sc' id='sc55'></a>“Visiting is most helpful for paying respect, 
Bhāradvāja. If one does not visit <span class='add'>a teacher</span>, one 
will not pay respect to him; but because one visits <span class='add'>a 
teacher</span>, one pays respect to him. That is why visiting is most helpful 
for paying respect.”</p>
```




</details>

<details>
 <summary><b>DN29 code excerpt: .lang</b></summary>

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


For more examples, browse through [SuttaCentral's 65,000+ legacy text files](https://github.com/suttacentral/sc-data/tree/html-clean5/html_text) (**Note:** the most up-to-date texts are currently being held on a separate branch from the master branch pending of the completion of site updates).


### Element and class list

The following is a list of typical HTML elements and classes used to code suttas for SuttaCentral which has been generated from markup of English legacy sutta files (to minimize duplication and clutter the elements of the above structural templates; some infrequently used, and anomalous examples have been removed).

For descriptions of SuttaCentral's different classes see [this test page](https://suttacentral.net/zz3/zz/test).

<details>
 <summary><b>Elements & classes</b></summary>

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
<blockquote>
<br>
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
<span>
<strong>
<table class='text-table'>
<td>
<title>
<tr>
<ul>
```

</details>

## Attribute order

With the aim of maintaining markup that's easy to read and batch manipulate [Code Guide's recommended attribute order](https://codeguide.co/#html-attribute-order) has been adopted:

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
- **Hyphens (`-`), en (`–`) & em dashes (`—`)** - again this will be language specific.