- [Templates](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#templates)
  - [Single sutta](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#for-a-single-sutta)
  - [Vagga-sutta](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#for-a-vagga-sutta)
- [Guiding principles](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#guiding-principles)
  - [Structure our HTML such that it assumes remixing is likely](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#structure-our-html-such-that-it-assumes-remixing-is-likely)
  - [In text pages, every `<article>` is a sutta, and no `<section>` is a sutta](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#in-text-pages-every-article-is-a-sutta-and-no-section-is-a-sutta)
  - [Every `<section>` represents some level in the Tipitaka hierarchy.](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#every-section-represents-some-level-in-the-tipitaka-hierarchy)
  - [Every `<section>` corresponds exactly with an item in the sidebar](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#every-section-corresponds-exactly-with-an-item-in-the-sidebar)
  - [`<hX>` elements represent the local hierarchy of the page](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#hx-elements-represent-the-local-hierarchy-of-the-page)
  - [Use `class` (not `id`), with values in Pali, for all supertitle structural info](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#use-class-not-id-with-values-in-pali-for-all-supertitle-structural-info)
  - [All `id` attributes are UIDs](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#all-id-attributes-are-uids)
- [Addendum](https://github.com/suttacentral/suttacentral/wiki/HTML-structure:-template-&-guiding-principles#addendum)

## Templates

**Note:** 
- SC uses single quotes (`'`) for attributes across all its HTML.
- "Baked" range-suttas are suttas that contain several suttas consolidated into an indivisible, single sutta, while "debaked" range-suttas contain suttas that can be meaningfully split into individual suttas. See the addendum for a list of debaked suttas.

### For a single sutta:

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

### For a baked range-sutta:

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

### For a debaked range-sutta:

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

## Guiding principles

These HTML templates will be applied to *all* texts on SC, including legacy HTML and segmented JSON. The aim is to ensure that we use HTML in the most semantic and appropriate way for our content.

In the segmented texts, the boilerplate will be extracted. Thus the `html` folder in `bilara-data` will start with `<header>` and end with the final close tag of the text, usually `</p>`.

This project was primarily undertaken by Aminah.

### Structure our HTML such that it assumes remixing is likely

Our HTML documents are weird, as each individual text appears as a part of something else (i.e. the Tipitaka). And in principle, there is no reason the texts should not be presented in various forms. We have already encountered this problem with, say the Dhammapada: is it best to present it as one sutta or many vaggas or many verses? There is no "right" answer.

### In text pages, every `<article>` is a sutta, and no `<section>` is a sutta

Each "sutta" is the bottom level of the Tipitaka's hierarchy, and consists of a relatively well-defined entity. A vagga or any higher level structure cannot be assumed to have any integral relationship (i.e., a vagga may be comprised of closely related texts or it may be things that are entirely unrelated.)

In turn, we should restrict the `<article>` element to the "sutta":

> The [`<article>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/article) element represents a complete, or self-contained, composition in a document

### Every `<section>` represents some meaningful structural level *above* or *below* the sutta

The `<section>` element is:

> a thematic grouping of content _([w3schools](https://www.w3schools.com/html/html5_semantic_elements.asp))_

> Each section should be identified, typically by including a heading _([MND](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section#Usage_notes))_

> the `<section>` element is appropriate only if the element’s contents would be listed explicitly in the document’s outline. _([W3C](https://www.w3.org/TR/html5/sections.html#the-section-element))_

And most usefully:

> A `<section>` forms part of something else. An `<article>` is its own thing. _([W3C](https://www.w3.org/TR/html5/sections.html#article-or-section))_

A sutta is a pre-existing thing, a teaching at a certain time or place, memorized and passed down as such and only arbitrarily added to a hierarchical structure. A vagga, pannasa, etc., on the other hand, has no existence or content of itself, it only serves to organize suttas. (Compare "files" and "folders" on your computer.)

When we come to a vagga-sutta (i.e. the AN Ones, etc.) the vagga is a "section" of an implicit higher-order structure (the pannasa), which itself is part of the nipata, which is part of the nikaya. We could imagine all of these contained in one HTML page with sections to organize them.

We also use `<section>` to subdivide the structures of larger suttas, which include multiple heading levels. So far this is only applied in the Vinaya, where the elaborate internal structure of the rules lends itself to such an approach. This enables us to, for example, style the different sections of the rules, which is not possible if we simply delimit structure by headings.

We thus have "outer" `<section>`s that wrap a group of texts, and "inner" `<section>`s that provide structure within a text. 

### Every outer `<section>` corresponds exactly with an item in the sidebar

We have a good, clear model: our usage corresponds nicely with the semantics of the elements.

### `<hX>` elements represent the local hierarchy of the page

Previously in the vagga-suttas we had multiple `<h1>` elements on a page. This was originally based on the older semantics of `<section>`, where the first child of a `<section>` should be `<h1>`. Since then the spec has changed.

As a normal page structure, it is more obvious to have the overall vagga heading as `<h1>` and the individual suttas as `<h2>`. However, this does create an inconsistency, as it would mean some suttas have titles as `<h1>` and others as `<h2>`.

So what is best? This is a problem arising from the complex Tipitaka hierarchy, applying elements that make sense both in their own immediate context, as well as in the overall structure. The deciding consideration here is this: the `<hX>` elements do not and cannot represent the full hierarchical structure of the Tipitaka, so they should represent the local hierarchy of the page.

So **we should have only one `<h1>` per page**. Normally this is a sutta title, but in vagga-suttas it is the vagga title. And vagga-suttas would use `<h2>` for the sutta title.

BTWs, never use `<a>` elements in headings.

### Use `class` (not `id`), with values in Pali, for all supertitle structural info

As intimated above, there is a correspondence between the section levels found in text files and the sidebar. Further, there is a correspondence with the supertitles, especially in light of [plans to markup up navigation in supertitles for segmented texts](https://github.com/suttacentral/suttacentral/issues/1322).

We should pay attention to these relations and ensure we use a consistent naming strategy in each case. For both supertitles and `<section>` we follow the strategy currently used for the sidebar URLs, that is, use the Pali terms for the structural elements.

This gets complicated when considering non-Pali texts, although these typically have a much simpler structure. In any case, we should use the same basic principle of following the naming as used in the sidebar. Although it should be noted that peyyāla divisions should be assigned `class='vagga'` (N.B. in the anomalous case of the Antara Peyyāla in SN12 the Satthusuttādi and Sikkhāsuttādipeyyālaekādasaka sections can be assigned `class='peyyala'`).

Since the nature of the hierarchies is complex, we cannot always relate things just by their kind. For example, sections of the Samyutta are called "samyutta" and sections of the Anguttara are called "nipata". Yet in terms of the hierarchy they play a similar role, and it is tempting to assign a more generic term such as "sub-division" to both. However, since such relations cannot always be anticipated in detail, we should *not* attempt to encode them in the HTML. Rather, such relations should be specified independently in JSON.

Since these are "kinds" of things, we should use a class rather than an ID for "vagga" etc. Further, all structural classes in supertitles should be in Pali.

Supertiles should be coded as lists as the examples given for sub/super-titles in [the spec]( https://www.w3.org/TR/html52/common-idioms-without-dedicated-elements.html#common-idioms-without-dedicated-elements) are more appropriately titles _for that thing_. However, supertitles are not really titles _for that thing_ (in most cases) but rather are hierarchical categories above the sutta. As such they are much more like a breadcrumb navigation.

[_Note that these terms are typically the last part of the sidebar/suttaplex URL, eg. /an3-dutiyapannasaka would be class='pannasaka'. It would probably be better to make these more clearly separate in the URL, i.e. an3-dutiya-pannasaka. We could then make the rule: every `<section>` has a class name that is identical with what follows the final hyphen in the URL. This may not be practical this would be, it's worth investigating anyway._

_It is also worth mentioning that the concept of "mix-&-match" sections at their different levels is something that is definitely an issue when it comes to EPUBs. There, an entire nikaya is included in what is essentially a single document. In future, we could imagine many different such uses._]

### All `id` attributes are UIDs

A naturally occurring result of the above structure is that it makes the use of IDs much clearer: all `id` attributes are UIDs.


***

### Addendum

Note that as of 17/6/2021 we have introduced a new format for verses in Bilara, which differes from that in legacy HTML. The legacy style is more concise and robust. The reason for the more verbose markup is that in the segmented texts, we sometimes get verses in Pali that are not translated (eg. because of repetition). But since the `<br>` tag is empty, it forces a line break all the same. So instead we wrap each line in a span.

Bilara style verse:

```
<blockquote class='gatha'>
  <p>
    <span class='verse-line'>“After a long time I see,  </span>
    <span class='speaker'>said the Buddha, </span> /* optional line identifying the speaker */
    <span class='verse-line'>a brahmin extinguished.  </span>
    <span class='verse-line'>Neither standing nor swimming,  </span>
    <span class='verse-line'>he’s crossed over clinging to the world.”</span>
  </p>
</blockquote>
```

Legacy style verse:

```
<blockquote class="gatha">
  <p>
    “After a long time I see  <br>
    a brahmin extinguished.  <br>
    Neither standing nor swimming,  <br>
    he’s crossed over clinging to the world.”<br>
  </p>
</blockquote>
```
