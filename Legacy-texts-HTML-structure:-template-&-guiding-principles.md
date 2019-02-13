# Legacy texts HTML structure: template & guiding principles

- [Templates](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#Templates)
  - [Single sutta](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#For-a-single-sutta)
  - [Vagga-sutta](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#For-a-vagga-sutta)
- [Guiding principles](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#Guiding-principles)
  - [Structure our HTML such that it assumes remixing is likely](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#Structure-our-HTML-such-that-it-assumes-remixing-is-likely)
  - [In text pages, every `<article>` is a sutta, and no `<section>` is a sutta](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#In-text-pages,-every-article-is-a-sutta,-and-no-section-is-a-sutta)
  - [Every `<section>` represents some level in the Tipitaka hierarchy.](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#Every-section-represents-some-level-in-the-Tipitaka-hierarchy)
  - [Every `<section>` corresponds exactly with an item in the sidebar](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#Every-section-corresponds-exactly-with-an-item-in-the-sidebar)
  - [`<hX>` elements represent the local hierarchy of the page](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#hX-elements-represent-the-local-hierarchy-of-the-page)
  - [Use classes (not ids), with values in Pali, for all supertitle structural info](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#Use-classes-not-ids-with-values-in-Pali-for-all-supertitle-structural-info)
  - [Things that are the thing are just named as the thing, but things that label the thing are named both as the thing and as the title of the thing](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#Things-that-are-the-thing-are-just-named-as-the-thing-but-things-that-label-the-thing-are-named-both-as-the-thing-and-as-the-title-of-the-thing)
  - [all `id` attributes are UIDs](https://github.com/suttacentral/suttacentral/wiki/Legacy-texts-HTML-structure-template-&-guiding-principles/#all-id-attributes-are-UIDs)




## Templates

### For a single sutta:

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="author" content="Bhikkhu Sujato">
  <title></title>
</head>
<body>
  <article class="sutta" id="an4.4" lang="en">
    <header>
      <p class="nikaya handle">Numbered Discourses</p>
      <p class="nipata handle">The Book of the Fours</p>
      <p class="pannasaka handle">The First Fifty</p>
      <p class="vagga handle">At Bhaṇḍagāma</p>
      <h1 class="sutta handle">4.4. Maimed (2)</h1>
    </header>
    <p> … </p>
    <footer class="metaarea">
      <p>…</p>
    </footer>
  </article>
</body>
</html>
```

### For a vagga-sutta:

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="author" content="Bhikkhu Sujato">
  <title></title>
</head>
<body>
  <section class="vagga" id="an1.21-30" lang="en">
    <header>
      <p class="nikaya handle">Numbered Discourses</p>
      <p class="nipata handle">The Book of the Ones</p>
      <h1 class="vagga handle">1.21–30. Useless</h1>
    </header>
    <article>
      <h2 class="sutta handle" id="an1.21">1.21</h2>
      <p>…</p>
    </article>
    <article>
      <h2 class="sutta handle" id="an1.22">1.22</h2>
      <p>…</p>
    </article>
    <footer class="metaarea">
      <p>…</p>
    </footer>
  </section>
</body>
</html>
```
## Guiding principles

These HTML templates are based on the following principles. They have also been drafted with consideration of the segmented texts, as the archetypal example, understanding that things get messier with the legacy HTML.

### Structure our HTML such that it assumes remixing is likely

Our HTML documents are weird, as each individual text appears as a part of something else (i.e. the Tipitaka). And in principle, there is no reason the texts should not be presented in various forms. We have already encountered this problem with, say the Dhammapada: is it best to present it as one sutta or many vaggas or many verses? There is no "right" answer.

<br>

### In text pages, every `<article>` is a sutta, and no `<section>` is a sutta

Each "sutta" is the bottom level of the Tipitaka's hierarchy, and consists of a relatively well-defined entity. A vagga or any higher level structure cannot be assumed to have any integral relationship (i.e., a vagga may be comprised of closely related texts or it may be things that are entirely unrelated.)

In turn, we should restrict the <article> element to the "sutta":

> The [`<article>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/article) element represents a complete, or self-contained, composition in a document

<br>

### Every `<section>` represents some level in the Tipitaka hierarchy

The `<section>` element is:

> a thematic grouping of content _([w3schools](https://www.w3schools.com/html/html5_semantic_elements.asp))_

> Each section should be identified, typically by including a heading _([MND](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section#Usage_notes))_

> the `<section>` element is appropriate only if the element’s contents would be listed explicitly in the document’s outline. _([W3C](https://www.w3.org/TR/html5/sections.html#the-section-element))_

And most usefully:

> A `<section>` forms part of something else. An `<article>` is its own thing. _([W3C](https://www.w3.org/TR/html5/sections.html#article-or-section))_

A sutta is a pre-existing thing, a teaching at a certain time or place, memorized and passed down as such and only arbitrarily added to a hierarchical structure. A vagga, pannasa, etc., on the other hand, has no existence or content of itself, it only serves to organize suttas. (Compare "files" and "folders" on your computer.)

When we come to a vagga-sutta (i.e. the AN Ones, etc.) the vagga is a "section" of an implicit higher-order structure (the pannasa), which itself is part of the nipata, which is part of the nikaya. We could imagine all of these contained in one HTML page with sections to organize them.

We could, in principle, be using `<section>` to subdivide the structures of larger suttas, which include multiple heading levels. However, we do not do this, and for good reason: adding sections below the sutta level serves no purpose.

<br>

### Every `<section>` corresponds exactly with an item in the sidebar

We have a good, clear model: our usage corresponds nicely with the semantics of the elements.

<br>

### `<hX>` elements represent the local hierarchy of the page

Previously in the vagga-suttas we had multiple `<h1>` elements on a page. This was originally based on the older semantics of `<section>`, where the first child of a `<section>` should be `<h1>`. Obviously the spec has changed.

As a normal page structure, it is more obvious to have the overall vagga heading as `<h1>` and the individual suttas as `<h2>`. However, this does create an inconsistency, as it would mean some suttas have titles as `<h1>` and others as `<h2>`.

So what is best? This is a problem arising from the complex Tipitaka hierarchy, applying elements that make sense both in their own immediate context, as well as in the overall structure. The deciding consideration here is this: the `<hX>` elements do not and cannot represent the full hierarchical structure of the Tipitaka, so they should represent the local hierarchy of the page.

So **we should have only one `<h1>` per page**. Normally this is a sutta title, but in vagga-suttas it is the vagga title. And vagga-suttas would use `<h2>` for the sutta title.

<br>

### Use classes (not ids), with values in Pali, for all supertitle structural info

As intimated above, there is a correspondence between the section levels found in text files and the sidebar. Further, there is a correspondence with the supertitles, especially in light of [plans to markup up navigation in supertitles for segmented texts](https://github.com/suttacentral/suttacentral/issues/1322).

We should pay attention to these relations and ensure we use a consistent naming strategy in each case. For both supertitles and `<section>` we follow the strategy currently used for the sidebar URLs, that is, use the Pali terms for the structural elements.

This gets complicated when considering non-Pali texts, although these typically have a much simpler structure. In any case, we should use the same basic principle of following the naming as used in the sidebar.

Since these are "kinds" of things, we should use a class rather than an ID for "vagga" etc. Further, all structural classes in supertitles should be in Pali.

[_Note that these terms are typically the last part of the sidebar/suttaplex URL, eg. /an3-dutiyapannasaka would be class="pannasaka". It would probably be better to make these more clearly separate in the URL, i.e. an3-dutiya-pannasaka. We could then make the rule: every `<section>` has a class name that is identical with what follows the final hyphen in the URL.This may not be practical this would be, it's worth investigating anyway._

_It is also worth mentioning that the concept of "mix-&-match" sections at their different levels is something that is definitely an issue when it comes to EPUBs. There, an entire nikaya is included in what is essentially a single document. In future, we could imagine many different such uses._]

<br>

### Things that are the thing are just named as the thing, but things that label the thing are named both as the thing and as the title of the thing

It is useful to have a simple way to target all titles, without having to rely on inference. Sometimes a title is `<h1>`, sometimes `<h2>`, sometimes ,`<p>`, sometimes it is in a `<header>`, sometimes not.

For `<section>` it is simpler, all `<section>`s have the same tag. Also, a section is the thing itself, i.e. a `<section>` tag includes the content of that section. But a title isn't the thing: it just labels it.

We should label the titles and supertitles by their exact thing (and if we need to relate them we can do that at a higher level), i.e. call a nipata a "nipata" and a samyutta a "samyutta", and where needed for the application, say "a nipata and a samyutta are the same level of the hierarchy". We should further assign the class `handle` for labelling a title or supertitle _as_ a title. [_We'll have to check if this needs disambiguating, maybe "label" or something would be better_]

<br>

### all `id` attributes are UIDs

A naturally occuring result of the above structure is that it makes the use of IDs much clearer: all `id` attributes are UIDs.

