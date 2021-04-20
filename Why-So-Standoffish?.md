This article is an explainer for the coding format used by SuttaCentral for our texts. Whereas most text is encoded with some kind of **inline markup**, we use **standoff markup**. This way the metadata—information about the text—is separate from the text itself; it “stands off”, ready to be used when needed.

This explainer is intended as a guide for non-technical interested parties, it does not assume any programming knowledge. I hope that it gives some background understanding as to why we do things the way we do, and encourages others to adopt similar methods.

###### Table of Contents

- [A history of markup](#a-history-of-markup)
- [The problem with inline markup](#the-problem-with-inline-markup)
- [`.docx`: an XML TV dinner](#docx-an-xml-tv-dinner)
- [TEI XML: fine dining](#tei-xml-fine-dining)
- [(x)HTML: a nice café brunch](#xhtml-a-nice-café-brunch)
- [The basic problem](#the-basic-problem)
- [Standoff markup in JSON: fresh raw ingredients](#standoff-markup-in-json-fresh-raw-ingredients)
- [There must be a catch, right?](#there-must-be-a-catch-right)
  - [BYO cook](#byo-cook)
  - [Fragility](#fragility)
  - [Limited granularity](#limited-granularity)

## A history of markup

Computers use binary code internally, but they need to communicate with humans, who use language expressed with alphabetic characters. So computer terminals were made using characters. It was soon found that bare characters were insufficient, and programmers began to explore ways to enrich the text output of terminals. 

From the 1960s various programming solutions were developed, culminating in “Standard Generalized Markup Language” (SGML), which was adopted as an ISO standard in 1986. SGML uses the now familiar `<angle bracket>` notation. It is a highly complex specification, and in practice is usually superseded by “Extensible Markup Language” (XML), a subset of SGML, and “Hypertext Markup Language” (HTML), which began as a subset but has branched off in some ways. There are other unrelated markup systems in use (for example LaTeX), but I'll pass these over.

XML is “extensible” which means that it can be extended and defined by the user per-application. This gives it a lot of flexibility, and today it is widely used for everything from mapping (QML) to images (SVG) to word processing documents (`.docx`, `.odt`), as well as a general data exchange format. With this generalizability comes a large overhead in complexity. It’s fair to say that [XML is used not because it’s great but because it’s there](https://multiversiondocs.blogspot.com/2018/03/the-end-of-xml.html). 

Scholastic text markup often uses the Text Encoding Initiative (TEI) specification. A number of Tipitaka projects make use of this, for example, VRI or CBETA. TEI is an incredible project in many ways, but its complexity is overbearing and hard to justify. Each detail of text-critical needs is, in theory, specified, but the problem is that each project has different demands, and it is virtually impossible to apply it consistently. That means that one of the promises of TEI—interoperability—is effectively useless. For this reason, it is not uncommon to find that long-term users of TEI are not all that enthusiastic about it. Of course it has its place, for example in detailed description of a hand-written manuscript.

HTML provides a set of default tags for the most common cases of document markup—such as `<p>` for “paragraph”, `<h1>` for “top level heading”—and various means of extending these, such as classes and attributes.  This strategy makes it robust, as any HTML application will recognize and handle the main structural tags, and other capability is progressively enhanced. In this way it is less brittle than XML, which must fully validate in order to work at all. HTML is simpler and requires less tooling than XML, and of course as the native markup language of the web, it can be served raw without transformation to a website, or for that matter to an EPUB, since they are just zipped HTML files. XML must be transformed to HTML for the web, and while this can be done well, usually it is not. Modern HTML is more than capable of handling the kinds of things that are needed for Buddhist texts: styles, metadata, and so on. Thus SuttaCentral maintains its legacy texts in pure modern HTML.

## The problem with inline markup

Nevertheless, our years of experience have exposed a number of problems inherent in the idea of inline markup. The most basic issue is that inline markup *mixes data and metadata*. There is no separation of concerns. It’s always better to separate out the different kinds of data, and combine them when needed. Unfortunately, while *separating* them is easy, *recombining* them is hard.  That is the problem solved by standoff markup.

But this is not easy to understand in the abstract, so let me give some examples. Since you may not be familiar with code, I’ll illustrate with something that everyone knows and loves: food!

## `.docx`: an XML TV dinner

Microsoft Word saves documents in the `.docx` format; the “x” isn’t there to look cool, it stands for “XML”. In fact `.docx` is just a bunch of zipped XML files. You can easily look inside it: change the extension to `.zip` and unzip it (make a backup first!) Inside is a whole bunch of files, which will differ according to your document. I don’t know much about how it all works, but basically these all tell Microsoft Word how to handle the file. Of course, this means that the document is heavily restricted to one specific piece of proprietary software. For my example, I'm using a random file I found on my computer, which is a French translation of MN1 Mūlapariyāya. Let’s see what’s inside!

First I see a few folders: docProps, _rels, word, as well as a XML file called content types. No idea what any of this means, but let’s try to find the actual content. It seems that that is in `word/document.xml`. Open it up in a text editor or browser (for XML files a browser will show you the underlying code, not the presentation as with HTML). 

Right, so we start with a lot of information about fonts and styles. This goes on for 422 lines before we reach the first actual text. This is all 100% useless, as it defines fonts that I don’t have on my computer, and languages not found in the document (eg. CJK languages), and anyway, I don‘t care about the style, I just want the text. Such style information should not be in the document but separated (as in HTML). You might think that this verbose nonsense would be confined to a preamble, but no, it continues throughout the document. Between the subheading and the first paragraph, for example, there are 200 lines of completely useless style information. And it keeps going in this way. Here’s the opening of the sutta proper.

```
<w:t>Moines !
</w:t>
</w:r>
</w:p>
<w:p>
<w:pPr>
<w:pStyle w:val="Formatlibre"/>
<w:keepNext w:val="false"/>
<w:keepLines w:val="false"/>
<w:pageBreakBefore w:val="false"/>
<w:widowControl/>
<w:suppressAutoHyphens w:val="false"/>
<w:bidi w:val="0"/>
<w:spacing w:lineRule="auto" w:line="216" w:before="0" w:after="0"/>
<w:jc w:val="both"/>
<w:rPr>
</w:rPr>
</w:pPr>
<w:r>
<w:rPr>
<w:rStyle w:val="None"/>
<w:rFonts w:eastAsia="ヒラギノ角ゴ Pro W3" w:cs="Times New Roman" w:ascii="Times New Roman" w:hAnsi="Times New Roman"/>
<w:caps w:val="false"/>
<w:smallCaps w:val="false"/>
<w:strike w:val="false"/>
<w:dstrike w:val="false"/>
<w:outline w:val="false"/>
<w:vanish w:val="false"/>
<w:color w:val="000000"/>
<w:spacing w:val="0"/>
<w:kern w:val="0"/>
<w:position w:val="0"/>
<w:sz w:val="26"/>
<w:sz w:val="26"/>
<w:u w:val="none"/>
<w:shd w:fill="auto" w:val="clear"/>
<w:vertAlign w:val="baseline"/>
<w:lang w:val="fr-FR"/>
</w:rPr>
<w:t>   
</w:t>
</w:r>
<w:r>
<w:rPr>
<w:rStyle w:val="None"/>
<w:rFonts w:eastAsia="Times New Roman" w:cs="Times New Roman" w:ascii="Times New Roman" w:hAnsi="Times New Roman"/>
<w:caps w:val="false"/>
<w:smallCaps w:val="false"/>
<w:strike w:val="false"/>
<w:dstrike w:val="false"/>
<w:outline w:val="false"/>
<w:vanish w:val="false"/>
<w:color w:val="000000"/>
<w:spacing w:val="0"/>
<w:kern w:val="0"/>
<w:position w:val="0"/>
<w:sz w:val="26"/>
<w:sz w:val="26"/>
<w:u w:val="none"/>
<w:shd w:fill="auto" w:val="clear"/>
<w:vertAlign w:val="baseline"/>
<w:lang w:val="fr-FR"/>
</w:rPr>
<w:t xml:space="preserve">  
</w:t>
</w:r>
<w:r>
<w:rPr>
<w:rStyle w:val="None"/>
<w:rFonts w:eastAsia="ヒラギノ角ゴ Pro W3" w:cs="Times New Roman" w:ascii="Times New Roman" w:hAnsi="Times New Roman"/>
<w:caps w:val="false"/>
<w:smallCaps w:val="false"/>
<w:strike w:val="false"/>
<w:dstrike w:val="false"/>
<w:outline w:val="false"/>
<w:vanish w:val="false"/>
<w:color w:val="000000"/>
<w:spacing w:val="0"/>
<w:kern w:val="0"/>
<w:position w:val="0"/>
<w:sz w:val="26"/>
<w:sz w:val="26"/>
<w:u w:val="none"/>
<w:shd w:fill="auto" w:val="clear"/>
<w:vertAlign w:val="baseline"/>
<w:lang w:val="fr-FR"/>
</w:rPr>
<w:t> 
</w:t>
</w:r>
<w:r>
<w:rPr>
<w:rStyle w:val="None"/>
<w:rFonts w:eastAsia="Times New Roman" w:cs="Times New Roman" w:ascii="Times New Roman" w:hAnsi="Times New Roman"/>
<w:caps w:val="false"/>
<w:smallCaps w:val="false"/>
<w:strike w:val="false"/>
<w:dstrike w:val="false"/>
<w:outline w:val="false"/>
<w:vanish w:val="false"/>
<w:color w:val="000000"/>
<w:spacing w:val="0"/>
<w:kern w:val="0"/>
<w:position w:val="0"/>
<w:sz w:val="26"/>
<w:sz w:val="26"/>
<w:u w:val="none"/>
<w:shd w:fill="auto" w:val="clear"/>
<w:vertAlign w:val="baseline"/>
<w:lang w:val="fr-FR"/>
</w:rPr>
<w:t xml:space="preserve"> 
</w:t>
</w:r>
<w:r>
<w:rPr>
<w:rStyle w:val="None"/>
<w:rFonts w:eastAsia="ヒラギノ角ゴ Pro W3" w:cs="Times New Roman" w:ascii="Times New Roman" w:hAnsi="Times New Roman"/>
<w:caps w:val="false"/>
<w:smallCaps w:val="false"/>
<w:strike w:val="false"/>
<w:dstrike w:val="false"/>
<w:outline w:val="false"/>
<w:vanish w:val="false"/>
<w:color w:val="000000"/>
<w:spacing w:val="0"/>
<w:kern w:val="0"/>
<w:position w:val="0"/>
<w:sz w:val="26"/>
<w:sz w:val="26"/>
<w:u w:val="none"/>
<w:shd w:fill="auto" w:val="clear"/>
<w:vertAlign w:val="baseline"/>
<w:lang w:val="fr-FR"/>
</w:rPr>
<w:t>–
</w:t>
</w:r>
<w:r>
<w:rPr>
<w:rStyle w:val="None"/>
<w:rFonts w:eastAsia="Times New Roman" w:cs="Times New Roman" w:ascii="Times New Roman" w:hAnsi="Times New Roman"/>
<w:caps w:val="false"/>
<w:smallCaps w:val="false"/>
<w:strike w:val="false"/>
<w:dstrike w:val="false"/>
<w:outline w:val="false"/>
<w:vanish w:val="false"/>
<w:color w:val="000000"/>
<w:spacing w:val="0"/>
<w:kern w:val="0"/>
<w:position w:val="0"/>
<w:sz w:val="26"/>
<w:sz w:val="26"/>
<w:u w:val="none"/>
<w:shd w:fill="auto" w:val="clear"/>
<w:vertAlign w:val="baseline"/>
<w:lang w:val="fr-FR"/>
</w:rPr>
<w:t xml:space="preserve"> 
</w:t>
</w:r>
<w:r>
<w:rPr>
<w:rStyle w:val="None"/>
<w:rFonts w:eastAsia="ヒラギノ角ゴ Pro W3" w:cs="Times New Roman" w:ascii="Times New Roman" w:hAnsi="Times New Roman"/>
<w:caps w:val="false"/>
<w:smallCaps w:val="false"/>
<w:strike w:val="false"/>
<w:dstrike w:val="false"/>
<w:outline w:val="false"/>
<w:vanish w:val="false"/>
<w:color w:val="000000"/>
<w:spacing w:val="0"/>
<w:kern w:val="0"/>
<w:position w:val="0"/>
<w:sz w:val="26"/>
<w:sz w:val="26"/>
<w:u w:val="none"/>
<w:shd w:fill="auto" w:val="clear"/>
<w:vertAlign w:val="baseline"/>
<w:lang w:val="fr-FR"/>
</w:rPr>
<w:t>Oui, Seigneur, répondirent les moines.
```

I promise, I’m not being snarky, I just chose this file at random and this is what I found! This is by no means unusual, `.docx` files are invariably full of this kind of thing. Why are they like this? To hide complexity from the user. Because they assume their users do not know or care what’s actually in their files, they prioritize short-term convenience over long-term stability, readability, and integrity. Their motivation is not to serve the user, but to keep them buying Microsoft products.

That’s why such files are like a frozen TV dinner. One pack, conveniently put together for you by a massive corporation, with everything you need. Just pop it in the microwave and eat it! Best not look to closely at the ingredients list. 

Now, TV dinners have their place. Sure, grab one from time to time. But they’re not really the basis of a healthy diet. One of their fundamental problems is that you can’t remove any ingredients. It’s all there, mixed up in one gloop, take it or leave it. And of course, the more ingredients you add, the harder it is to separate them. And while you might be able to pick out the broccoli, there’s no way you can ever extract the added chemicals.

Word documents are fine for lots of uses: student essays, corporate letters or internal documents, and so on. But they were never meant for long-term, professional document preservation, and it’s a mistake to keep any serious textual work in this format.

## TEI XML: fine dining

Here’s an example of a Pali text in TEI format. This was part of Marcus Bingenheimer’s [*A Digital Comparative Edition and Partial Translation of the Shorter Chinese Saṃyukta Āgama (T.100)*](http://buddhistinformatics.chibs.edu.tw/BZA/), and represents an excellent quality of markup.

```
<head>Sujātasuttaṃ</head>
        <p>From the VRI Chaṭṭa Saṅgāyana edition. PTS: SN, II, 278. This is part of the text-cluster of BZA (T.100) sutra 001.</p>
      </div>
    </front>
    <body xml:lang="pi">
      <anchor type="start" xml:id="pts.sn.02.278"/>
      <div type="parallel">
        <p>
          <name type="place">Sāvatthiyaṃ</name>viharati.</p>
        <p>Atha kho āyasmā <name type="person">sujāto</name>
            yena bhagavā tenupasaṅkami. Addasā kho bhagavā āyasmantaṃ sujātaṃ dūratova āgacchantaṃ. 
            Disvāna bhikkhū āmantesi– “ubhayenevāyaṃ, bhikkhave, kulaputto sobhati– yañca 
            abhirūpo dassanīyo pāsādiko paramāya vaṇṇapokkharatāya samannāgato, yassa 
            catthāya kulaputtā sammadeva agārasmā anagāriyaṃ pabbajjanti tadanuttaraṃ 
            brahmacariyapariyosānaṃ diṭṭheva dhamme sayaṃ abhiññā sacchikatvā upasampajja 
            viharatī”ti.
          </p>
        <p>Idamavoca bhagavā…pe… satthā–</p>
        <lg>
          <l>“Sobhati vatāyaṃ bhikkhu, ujubhūtena cetasā;</l>
          <l>vippayutto visaṃyutto, anupādāya nibbuto;</l>
          <l>dhāreti antimaṃ dehaṃ, jetvā māraṃ savāhinin”ti.</l>
        </lg>
      </div>
    </body>
```

Note what’s here: 

- frontmatter is clearly defined. It includes a marked head and source description, which could be marked up more clearly.
- body includes a reference to PTS edition. However this does not use a TEI semantic tag such as `<ref>`.
- text is marked as a parallel
- names of places and persons are labelled, this is handy!
- Verse uses TEI dedicated markup style

So that's all good, nice and clear. There’s nothing here that couldn’t be done more easily in HTML, though.

The long-standing GRETIL project has digitized many of the available Sanskrit and other texts. The markup style has always been minimal, barely more than plain text. recently they have begun serving TEI versions of their texts. Let’s see what they have! This is from a Sanskrit [Anityasutra](http://gretil.sub.uni-goettingen.de/gretil/corpustei/sa_anityatAsUtra.xml) text.

The text comes with an extensive preamble that describes the markup system. Here is the start of the text.

```
<body>
<p>Anityatā-sūtram</p>
<p>om namaḥ sarvajñāya //</p>
<p>
    1. evam mayā śrutam, ekasmin samaye bhagavān śrāvastyāṃ viharati sma 
    (<hi rend="bold">As 31</hi>) jetavane 'nāthapiṇḍasyārāme mahatā bhikṣusaṃghena 
    sārdham ardhatrayodaśabhir bhikṣuśataiḥ //
</p>
```

Here the text elements are all `<p>`, and there is nothing to indicate the heading. Again, we find that references do not use semantic `<ref>` tags, but simply render a highlight as bold. Any advantage to this markup is mitigated by the practice of enclosing them in (brackets), meaning that the main text is still polluted with extraneous characters. Moreover, there are paragraph numbers left as just plain text, with no markup to distinguish them. 

So what we’ve learned from here is that TEI isn’t TEI. Of itself, it offers a vastly detailed and sophisticated capability. However in practice the Buddhist texts in TEI may not make use of even the simple and obvious methods of markup references and the like. This is not to criticize these projects, of course: like all of us in the field, we work on a vast range of content with far too little resources. But I suspect that it is generally the case that TEI is best suited for smaller projects requiring intensive markup, such as a diplomatic edition of a manuscript, and offers few if any advantages over HTML for most projects.

## (x)HTML: a nice café brunch
Now let’s look at the source files for the Mahāsaṅgīti (MS) edition of the Pali canon. As a caveat, I do not have access to the original XML source, only the HTML files served over the web. And these have been processed in various ways. Still, it’s a fair example. Technically the file is HTML, but it contains some XML-style features. These files were produced in the mid-00s, so they don’t use semantic tags introduced in HTML5 (`<nav>`, `<article>`, etc.), which provide a more detailed and clear document structure.

Here’s the first paragraph of MN 1. 


```
<html>
    <head>
        <title></title>
    </head>
    <body>
    <CRUMBS>
        <a href="/">Home</a> » <a href="/tipitaka/9M">9M Mūlapaṇṇāsapāḷi</a> » <a href="/tipitaka/9M/1">1 Mūlapariyāyavagga</a>
    </CRUMBS>
    <heading>1.1 Mūlapariyāyasutta</heading>
    <span class="hidden">Mūlapariyāyavagga</span>
    <span class="hidden">Mūlapariyāyasutta</span>
    <p><a class="msdiv" id="1."></a><a class="ms" id="p_9M_2"></a>
        Evaṃ me sutaṃ—  ekaṃ samayaṃ bhagavā ukkaṭṭhāyaṃ viharati subhagavane sālarājamūle. 
        Tatra kho bhagavā bhikkhū āmantesi—  “bhikkhavo”ti. “Bhadante”ti te bhikkhū bhagavato 
        paccassosuṃ. Bhagavā etadavoca—  “sabbadhammamūlapariyāyaṃ vo, bhikkhave, desessāmi. 
        Taṃ suṇātha, sādhukaṃ manasi karotha, bhāsissāmī”ti. “Evaṃ, bhante”ti kho te bhikkhū 
        bhagavato paccassosuṃ. Bhagavā etadavoca— </p>
```

So what do we have? A rudimentary header defining the HTML file. This would have been filled out in the application itself.

To start the content, we have a set of breadcrumbs, marked with the custom tag `<CRUMBS>`. This isn’t valid HTML, but it expresses the purpose clearly enough. (In modern HTML we’d use `<nav>` for this.) The navigation items use hard-coded URLs, so they will break outside of this specific context. The main problem is, though, why are we defining the navigation in the text file? Navigation is not a feature of a text, but of an application. In SC, such data is abstracted and kept somewhere else, then used by the application as needed.

Next we have a `<heading>` tag, which again is invalid HTML. It should be assigned `<h1>` . (When a web browser sees invalid tags like this, it doesn’t break the document, rather it simply treats them as a generic `<span>`. So you can use them, but it’s not a good idea.)

Now we have two “hidden” spans, which repeat the titles of the vagga and the sutta. There must be some reason why they put these in there, but it’s not clean. Still, at least the intent is clear.

Now we have the first paragraph, which is proper HTML. It begins with some reference numbers, marked up with classes and IDs in `<a>` tags. Such tags are normally used for links, i.e. to point from one place to another. So the use here is appropriate. There is no actual content in the links, so they must have been processed by CSS or JS to show the references when needed. We do a similar thing on SC. The references apply to the MS editions own internal structure, not to alternate editions.

The remainder of the paragraph is simple plain text.

It should be obvious how much clearer and better structured this is compared to the `.docx` system. A few things could be improved, and we have done so in SC’s HTML, but on the whole this is good markup. 

Notice how even such a simple example includes a variety of things:

- document structure (body, heading, paragraph)
- navigation logic 
- styles (“hidden”)
- reference metadata

The MS edition includes other information, namely notes and variant readings. This was maintained in a complex system that I don’t understand. But in essence, such data was in a kind of “standoff” system, kept in separate files, and added as need by a combination of matching reference numbers and text. Like I said, I don’t fully understand it. In any case, in SC we added such information to the HTML files themselves.

Okay, so I think of this approach as a nice café brunch. It’s light, clean, and healthy. The meal is pre-prepared, so you don’t get separation, except for the variants and notes, which are side-sauces. But it was lovingly crafted by actual human beings who cared about their work and wanted you to have the best.  

Such files can easily be taken up and re-applied in another context. The application logic might be adapted, but overall it is quite flexible. SuttaCentral’s Pali files were based on this, and look something like this:

```
<html>
    <head>
        <title></title>
    </head>
    <body>
<article>
    <header>
        <span>Mūlapariyāyavagga</span>
        <h1>Mūlapariyāyasutta<h1>
    </header>
    <p>
        <a class="msdiv" id="1."></a><a class="ms" id="p_9M_2"></a>
        <span class='evam'>Evaṃ me sutaṃ</span>—  ekaṃ samayaṃ bhagavā 
        ukkaṭṭhāyaṃ viharati subhagavane sālarājamūle. Tatra kho bhagavā 
        bhikkhū āmantesi—  “bhikkhavo”ti. “Bhadante”ti te bhikkhū bhagavato 
        paccassosuṃ. Bhagavā etadavoca—  “sabbadhammamūlapariyāyaṃ vo, 
        bhikkhave, desessāmi. Taṃ suṇātha, sādhukaṃ manasi karotha, 
        bhāsissāmī”ti. “Evaṃ, bhante”ti kho te bhikkhū bhagavato paccassosuṃ. 
        Bhagavā etadavoca— 
    </p>
```

It’s pretty similar, but eliminates unwanted data, uses modern semantic HTML, and adds some decorative classes; we use class `evam` to style the opening phrase with small-caps. I haven't changed the reference data here, but in our files we have added other references to eg. PTS editions.

Compared to the MS edition, we have removed some kinds of information: navigation logic and styles. But there is still a variety of data here, and it all starts to add to greater complexity. The more information is included, the harder it is to handle. The more errors will appear, and the more complex the application needs to be to make sense of it all. It gets brittle fast. While we avoid the problem of meaningless junk found in `.docx` files, even meaningful information is a burden to handle.

## The basic problem

There is one fundamental limitation that markup can never overcome: it is always restricted to one file and one set of content.

Consider the situation on SuttaCentral, where we have 26 translations of this text, in addition to the root Pali. Every single one of these translations must have its own markup, its own reference numbers, its own document structure. None of this can be shared. If someone makes a note in the English translation about an issue in the text, readers in other languages have no access to this. 

## Standoff markup in JSON: fresh raw ingredients

When we reached the end of the road in applying inline markup, we started to investigate the possibilities of standoff. This approach is being developed by a number of people, including long-time users of TEI. Our system enable us to extract almost all the information from the actual text and recombine it at will. Does it have its own limitations and drawbacks? Sure does! I’ll discuss some below.

So, how does it work? Essentially, every “segment” of text is assigned a number. The same number is used for each different kind of data. There is no limit to the amount of data or data types. They can be combined at will simply by matching the numbers. 

“Segment” is a loose term that approximately means “a small meaningful and translatable span of text”. It might be a sentence, a line of verse, a clause, or a doctrinal statement. Our Pali texts were first segmented automatically relying on punctuation breaks, then manually corrected. We aim for stability, but minor changes are still being made for consistency and accuracy. Since the system is maintained as open-source on Github, there is an indelible public record of all changes, no matter how small.

Here is the same Pali text as above. It lives at the following canonical URL:     
https://github.com/suttacentral/bilara-data/blob/published/root/pli/ms/sutta/mn/mn1_root-pli-ms.json

```
  "mn1:0.1": "Majjhima Nikāya 1 ",
  "mn1:0.2": "Mūlapariyāyasutta ",
  "mn1:1.1": "Evaṁ me sutaṁ—",
  "mn1:1.2": "ekaṁ samayaṁ bhagavā ukkaṭṭhāyaṁ viharati subhagavane sālarājamūle. ",
  "mn1:1.3": "Tatra kho bhagavā bhikkhū āmantesi: ",
  "mn1:1.4": "“bhikkhavo”ti. ",
  "mn1:1.5": "“Bhadante”ti te bhikkhū bhagavato paccassosuṁ. ",
  "mn1:1.6": "Bhagavā etadavoca: ",
```

Each string of text is a JSON key/value object. There is no style, markup, or anything else, just the text (and punctuation if we are to be finicky!) 

The ID is split into two parts:

- Before the colon is the text identifier. This is a unique identifier for this specific text (usually a sutta): `mn1:`
- After the colon is the segment identifier. This identifies the specific segment, usually a section and segment: `:1.1`


Notice that the heading information (which is not technically from a manuscript) is assigned a zeroth level number (`:0.1`), while the actual sutta begins at `:1.1`. 

The HTML is kept in a separate file. It lives here:     
https://github.com/suttacentral/bilara-data/blob/published/html/pli/ms/sutta/mn/mn1_html.json

```
  "mn1:0.1": "<article id='mn1'><header><ul><li class='division'>{}</li></ul>",
  "mn1:0.2": "<h1 class='sutta-title'>{}</h1></header>",
  "mn1:1.1": "<p><span class='evam'>{}</span>",
  "mn1:1.2": "{}",
  "mn1:1.3": "{}",
  "mn1:1.4": "{}</p>",
  "mn1:1.5": "<p>{}",
  "mn1:1.6": "{}</p>",
```

If we want to serve an HTML document on a website, we recombine the two by matching the segment number and inserting text instead of the `{}` placeholder. Sometimes we don’t want HTML, for example if we are creating audio from text. Then we simply omit this step.

And we can now use exactly the same method for the translation, which lives here:    
https://github.com/suttacentral/bilara-data/blob/published/translation/en/sujato/sutta/mn/mn1_translation-en-sujato.json


```
  "mn1:0.1": "Middle Discourses 1 ",
  "mn1:0.2": "The Root of All Things",
  "mn1:1.1": "So I have heard. ",
  "mn1:1.2": "At one time the Buddha was staying near Ukkaṭṭhā, in the Subhaga Forest at the root of a magnificent sal tree. ",
  "mn1:1.3": "There the Buddha addressed the mendicants, ",
  "mn1:1.4": "“Mendicants!” ",
  "mn1:1.5": "“Venerable sir,” they replied. ",
  "mn1:1.6": "The Buddha said this: ",
```

This is already super-useful. Now the root and translation use exactly the same HTML, no need to re-invent the wheel. Moreover, we can easily match the two versions line-by-line, as you can see on SuttaCentral. Or serve them independently: it’s entirely up to you.

Another benefit is that we now automatically have a detailed and consistent way of referring to the texts by an ID, comparable to the Biblical “chapter and verse”. And that same reference will apply not only to the Pali, but to any translation!

Let’s enrich it with some more data. There is a reference file with the following information, it lives here:    
https://github.com/suttacentral/bilara-data/blob/published/reference/pli/ms/sutta/mn/mn1_reference.json

```
  "mn1:1.1": "bj10.2, cck12.1, csp1ed9.1, csp2ed9.1, dr12.1, ms9M_2, msdiv1, ndp9.3, nya1, pts-vp-pli1.1, sc1, sya12.1, vri12.1",
  ```

This gives us references in a dozen different editions, such as the VRI and PTS editions, as well as lesser-known Asian editions. Again, these references are immediately available regardless of translation language. So if I’m, say, a French woman trying to study Suttas in rural Thailand, and my only Pali text is the edition found in my monastery, there it is!

The beauty of this approach is that we can continue to add more information indefinitely. Variant readings, comments and notes, new translation languages, different Pali editions, different markup systems, anything we like really. In Brahmali’s Vinaya translation we add detailed structural markup defining the different portions of the text, as rules, origin stories, and so on. Since everything is cleanly separated we can simply take what we need and leave aside the rest.

This is like having a selection of fresh raw ingredients in your kitchen. Yes, it’s a little more work to put them together. But you can add and combine them in exactly the way that you want, and vary it every time if you like. And you know that, at the end of the day, there is nothing in your meal that doesn’t belong. 

For our main SuttaCentral site, here is how we cook it. Others don’t have to do it in the same way, but still, we recommend this as a reference implementation.

```
<p>
    <span class="evam">
	<span class="segment" id="mn1:1.1">
		<span class="reference">
			<a class="sc" id="1.1" href="#1.1" title="SuttaCentral segment number">1.1</a>
			<a class="pts" title="Pali Text Society vol/page number." id="vp-pli1.1" href="#vp-pli1.1">vp-pli1.1</a>
		</span>
		<span class="translation" lang="en">
			<span class="text">So I have heard.  </span>
		</span>
		<span class="root" translate="no" lang="pli">
			<span class="text">Evaṁ me sutaṁ—</span>
		</span>
	</span>
    </span>
	<span class="segment" id="mn1:1.2">
		<span class="reference">
			<a class="sc" id="1.2" href="#1.2" title="SuttaCentral segment number">1.2</a>
		</span>
		<span class="translation" lang="en">
			<span class="text">At one time the Buddha was staying near Ukkaṭṭhā, 
			in the Subhaga Forest at the root of a magnificent sal tree.  </span>
		</span>
		<span class="root" translate="no" lang="pli">
			<span class="text">ekaṁ samayaṁ bhagavā ukkaṭṭhāyaṁ viharati subhagavane 
			sālarājamūle.  </span>
		</span>
	</span>
	<span class="segment" id="mn1:1.3">
		<span class="reference">
			<a class="sc" id="1.3" href="#1.3" title="SuttaCentral segment number">1.3</a>
		</span>
		<span class="translation" lang="en">
			<span class="text">There the Buddha addressed the mendicants,  </span>
		</span>
		<span class="root" translate="no" lang="pli">
			<span class="text">Tatra kho bhagavā bhikkhū āmantesi:  </span>
		</span>
	</span>
	<span class="segment" id="mn1:1.4">
		<span class="reference">
			<a class="sc" id="1.4" href="#1.4" title="SuttaCentral segment number">1.4</a>
		</span>
		<span class="translation" lang="en">
			<span class="text">“Mendicants!”  </span>
		</span>
		<span class="root" translate="no" lang="pli">
			<span class="text">“bhikkhavo”ti.  </span>
		</span>
	</span>
</p>
```

The features here are:

- Includes root text, English translation, and reference numbers
- The HTML structure accurately represents the underlying data. 
- Class names are clear and tell you exactly what it is.
- Different language strings have a `lang` tag.
- Root text is labelled "do not translate" so that eg. Google translate will leave it alone.

Styling (line by line, side by side, etc.) is done via CSS grid. Elements can be shown or hidden or rearranged trivially by just adding or removing a CSS class, resulting in robust and near-instantaneous changes even on a very long text like DN 16. This is possible because the HTML structure is good. Once that is done, presentation is simple. 

We can easily enrich the text without cluttering the markup. For example our Vinaya texts include structural classes that allow you to easily distinguish between different parts of the text. You can see that here if you enable "Highlight text-critical details"

https://suttacentral.net/pli-tv-bu-vb-ay1/en/brahmali

## There must be a catch, right?

Sure! Here are a few.

### BYO cook

Since the data is “uncooked” you’ll have to figure out how to cook it. You can roll your own solution, or use our [Bilara i/o script](https://github.com/suttacentral/bilara-data/blob/published/README.md#bilara-io), which extracts the data into pretty much any form you like. You can, for example, pull all the data for MN into a spreadsheet, delete the columns you don't want, then export it as a text file. A simple regex find/replace will put the text in the markup, and you’re ready to go. If you want a more customized solution, ask us, or work with your own programmers. 

This might seem like a hassle, but having wrangled tens of thousands of files in HTML, XML, `.docx`, `.odt`, PDF, OCR images, plain text, database export, and just about anything else, I can say with confidence that this way is a heck of a lot easier.

### Fragility

Since the different kinds of data are maintained in separate files, it is possible that they will get out of sync. Someone might edit a file by hand, and suddenly the numbers do not match any more.

We have developed a suite of scripts for parsing and analyzing Bilara texts for various such issues. For example, we check whether the segment numbers are sequential, whether each text segment has HTML, whether the Pali text matches that in the original source files, and so on. 

So far this is working fine for us, but there is definitely room for improvement here.

### Limited granularity

A more fundamental limitation is that we have no granularity below the segment level. This means, for example, that references are inexact: they point to the segment, not to the exact letters on which the page breaks. 

For variant readings, we get around this by defining the lemma in the variant:    
https://github.com/suttacentral/bilara-data/blob/published/variant/pli/ms/sutta/mn/mn1_variant-pli-ms.json

```
  "mn1:3.2": "pathaviṁ → paṭhaviṁ (bj, sya-all, km, pts1ed)",
  ```

We support simple markdown for very basic inline markup, such as adding italics to a Pali word in a translation. But we try to limit this as much as possible.

Such a system could be extended to handle texts based on manuscripts where we need to indicate, for example, reconstructed or uncertain text. 

However a more sophisticated solution would use so-called “standoff properties”. This is an emerging method where metadata is defined by indicating the characters over which the metadata would apply. Such a system enables any degree of exactitude. However the trick is, what happens if the characters change? There needs to be a sophisticated tooling to handle such cases. 


- The Codex – an Atlas of Relations    
https://zfdg.de/sb004_008
- SPEEDy standoff properties editor    
https://github.com/argimenes/standoff-properties-editor