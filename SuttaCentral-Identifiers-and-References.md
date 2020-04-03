SuttaCentral segmented documents rely on identifiers that uniquely specific atomic units of semantic meaning. A *SuttaCentral Identifier* can refer to a single document (e.g., *MN1*) or a single segment:

> [MN1:171.4](https://suttacentral.net/mn1/en/sujato#mn1:171.4): Because he has understood that relishing is the root of suffering,

Where a *SuttaCentral Identifier* identifies a unique document and/or segment, we also introduce the concept of a *SuttaCentral Reference* that allows us to reference multiple documents and/or segments. For example, <kbd>MN1, MN2</kbd> is a *SuttaCentral Reference* that references two suttas, MN1 and MN2.

## SuttaCentral Identifier
A *SuttaCentral Identifier* uniquely identifies a segment or a segmented document. For example, `Majjhima Nikaya 1` is identified as **MN1**. 

*SuttaCentral Identifiers* can be qualified with language and author. For example, the English translation of MN1 by Bhante Sujato is identified as **mn1/en/sujato**. Note that identifiers are case independent and internally stored as lowercase.



## SuttaCentral Reference
Informally, a *SuttaCentral Reference* is simply a list of *SuttaCentral Identifiers*. The following are all examples of *SuttaCentral References*:

* MN1
* MN1, MN2
* MN1:171.4
* MN1:171.4, MN1:171.5

## Simple Ranges
Although the comma allows us to reference arbitrary collections of segments and documents, it suffers from verbosity. Because of this, we allow ranges in *SuttaCentral References*. Here is a range of documents:

`MN1-2`

Here is a range of segments:

`MN1:171.4-5`

Ranges allow us to express a list of *SuttaCentral Identifiers* concisely and precisely. The dash in "4-5" literally stands for "4 and all the numbers up to and including 5". Since ranges are historical, they can also be used in *SuttaCentral Identifiers* for documents that aggregate content:

`AN1.1-10`

Ranges work quite well on their own to shorten lists. And we can even use them in lists. In the following we reference a range of segments (i.e., `MN1:171.4-5`) as well as an entire sutta (i.e., `MN2`):

`MN1:171.4-5, MN2`

Yet even with ranges, we can sometimes get long lists. Suppose we wish to reference the following four segments:

    an2.1:1.1: So I have heard. 
    an2.1:1.2: At one time the Buddha was staying near Sāvatthī in Jeta’s Grove, Anāthapiṇḍika’s monastery. 
    an2.1:1.3: There the Buddha addressed the mendicants,   
    => an2.1:1.4: “Mendicants!”
    => an2.1:1.5: “Venerable sir,” they replied.
    => an2.1:1.6: The Buddha said this:
    => an2.1:2.1: “There are, mendicants, these two faults.
    an2.1:2.2: What two? 

For the above, we could have the rather cumbersome: `an2.1:1.4-6, an2.1:2.1` 

Or we could use **extended ranges**

## Extended Ranges
An extended range operates at the highest level within a document. In the preceding example, we struggled with: 

`an2.1:1.4-6, an2.1:2.1` 

Extended ranges provide a more compact syntax that allows us to rephrase the above as "all segments between 1.4 and 2.1, inclusive":

`an2.1:1.4--2.1`

## Legacy References
Since SuttaCentral documents may refer to legacy sources, legacy references such as <kbd>pts-vp-pli1.2</kbd> may appear within SuttaCentral documents. The degree of support for legacy references may vary between SuttaCentral applications and the degree of support for legacy references should be individually documented by each SuttaCentral application. Examples of legacy references can be found in [bilara-data/reference](https://github.com/suttacentral/bilara-data/tree/master/reference)

## Use in URLs

The use of SuttaCentral References and Identifiers is URLs is to just use them directly as local HTML links following the `#` symbol. Note that the ID prefix is part of the actual file name:

* <kbd>https://suttacentral.net/mn1/en/sujato#mn1:171.4</kbd>

If no segment is referenced, the above simplifies to:

* <kbd>https://suttacentral.net/mn1/en/sujato</kbd>

Web applications will typically not support all possible SuttaCentral References. In particular, ranges comprising multiple suttas may be difficult to represent with web applications designed for singular display of a sutta. Nevertheless, each SuttaCentral application must designate appropriate responses to arbitrary syntactically correct SuttaCentral References and Identifiers in their URLs, even if the appropriate response is simply to say "X is not supported".

## Examples
With the above syntax, we can now express the following in a **SuttaCentral Reference**:

* `an1.10-11` the last sutta in AN1.1-10 as well as the first sutta in AN1.11-20
* `an1.10:1,an1.11:0.1` the last three segments of AN1.1-10 as well as the first segment of AN1.11-20
* `an1.1:1.1--an1.5:1.3` all segments from AN1.1:1.1 through AN1.5:1.3, inclusive
* `an1.1:1.1--an1.5:1.3/en/sujato` all segments from AN1.1:1.1 through AN1.5:1.3, inclusive, as translated by Bhante Sujato in English

## Tricky cases: zeros, carets, and alphabetics

### Headings in root text use zeroth level

Typically the texts start numbering with a `1`, which does not account for the heading. Thus to number the heading we use a zeroth level. When headings appear at the start of a sutta this is simple, for example:

```
mn1:0.1: first line of supertitle
mn1:0.2: second line of supertitle
mn1:0.3: Main Heading
mn1:1.1: Beginning of text.
```
### Subheadings use zeroth level or, when necessary, caret

By subheading we mean any heading of `<h2>`–`<h6>` that appears inside a text. 

Normally a subheading takes a zeroth level.

```
mn1:4.7: and they all lived happily ever after.
mn1:5.0: A New Beginning
mn1:5.1: Once upon a time,
```

However, in certain (hopefully rare) cases, a subheading may appear in the middle of a section. This happens when a pre-existing set of sections is used, and the Mahasangiti text inserts a heading in the middle. 

```
mn1:4.7: and the wolf licked its lips.
mn1:4.8^0: A Perilous Sleep
mn1:4.8: Unbeknownst to little Red Riding Hood,
```

### Added segments use alphabetic notation

Sometimes a translation or edition adds segments that do not exist in the root text. This may be because of handling abbreviations differently, or adding headings for clarity. In such cases a segment uses alphabetic notation to make it unambiguous.

An example from the Vinaya uses an alphabetic identifier to indicate an appended segment that implicitly exists in the root text.

```
  "pli-tv-bi-vb-np6:2.3.4": "if there are dangers; ",
  "pli-tv-bi-vb-np6:2.3.4a": "if she is insane; ", 
```

Sometimes alphabetic notation is combined with caret to indicate "added preceding segment". Here is an example from the Vinaya, where a caret *precedes* the non-caret version and indicates an annotational inserted segment not in the root text:

```
  "pli-tv-bu-vb-ss5:4.5.66": "The permutation series on momentary wives is finished. ",
  "pli-tv-bu-vb-ss5:4.6.1^a": "Mediating between a man and one protected by her mother: a single motive ",
  "pli-tv-bu-vb-ss5:4.6.1": "A man sends a monk, saying, ",
```

Such careted segments may indicate a section heading that is not found in the original. Note that such usage is characteristic of the Vinaya, which is a highly structured text. Here is an example of what such markup looks like.

```
"pli-tv-bi-vb-np12:2.1.16": "{}</p></article></section>",
"pli-tv-bi-vb-np12:2.1.17^a": "<section class='vinaya-cakka'><h2>{}</h2>",
"pli-tv-bi-vb-np12:2.1.17": "<p>{}",
```

If there are more than 26 added segments, use `aa`, `ab`, `ac`,...,`ba`,`bb` etc.

## Frequently Asked Questions

* **Can I search for a SuttaCentral Reference?** In general, yes. Our goal is to support the referencing, retrieval and display of segments and/or documents referenced. In specific contexts, it might not be possible to display some references with current implementations of particular SuttaCentral applications and/or web sites. Over time this will improve.