SuttaCentral segmented documents rely on identifiers that uniquely specific atomic units of semantic meaning. A *SuttaCentral Identifier* can refer to a single document (e.g., *MN1*) or a single segment:

> [MN1:171.4](https://suttacentral.net/mn1/en/sujato#mn1:171.4): Because he has understood that relishing is the root of suffering,

Where a *SuttaCentral Identifier* identifies a unique document and/or segment, we also introduce the concept of a *SuttaCentral Reference* that allows us to reference multiple documents and/or segments. For example, <kbd>MN1, MN2</kbd> is a *SuttaCentral Reference* that references two suttas, MN1 and MN2.

### SuttaCentral Identifier
A *SuttaCentral Identifier* uniquely identifies a segment or a segmented document. For example, `Majjhima Nikaya 1` is identified as **MN1**. 

*SuttaCentral Identifiers* can be qualified with language and author. For example, the English translation of MN1 by Bhante Sujato is identified as **mn1/en/sujato**. Note that identifiers are case independent and internally stored as lowercase.



### SuttaCentral Reference
Informally, a *SuttaCentral Reference* is simply a list of *SuttaCentral Identifiers*. The following are all examples of *SuttaCentral References*:

* MN1
* MN1, MN2
* MN1:171.4
* MN1:171.4, MN1:171.5

### Simple Ranges
Although the comma allows us to reference arbitrary collections of segments and documents, it suffers from verbosity. Because of this, we allow ranges in *SuttaCentral References*. Here is a range of documents:

`MN1-2`

Here is a range of segments:

`MN1:171.4-5`

Ranges allow us to express a list of *SuttaCentral Identifiers* concisely and precisely. The dash in "4-5" literally stands for "4 and all the numbers up to and including 5"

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

### Extended Ranges
An extended range operates at the highest level within a document. In the preceding example, we struggled with: 

`an2.1:1.4-6, an2.1:2.1` 

Extended ranges provide a more compact syntax that allows us to rephrase the above as "all segments between 1.4 and 2.1, inclusive":

`an2.1:1.4--2.1`

### Legacy References
Since SuttaCentral documents may refer to legacy sources, legacy references such as <kbd>pts-vp-pli1.2</kbd> may appear within SuttaCentral documents. The degree of support for legacy references may vary between SuttaCentral applications and the degree of support for legacy references should be individually documented by each SuttaCentral application. Examples of legacy references can be found in [bilara-data/reference](https://github.com/suttacentral/bilara-data/tree/master/reference)

### Use in URLs

The canonical use of SuttaCentral References and Identifiers is URLs is to just use them directly. For example:

* <kbd>https://suttacentral.net/en/sujato/mn1</kbd>
* <kbd>https://suttacentral.net/en/sujato/mn1:171.4</kbd>

Given that SuttaCentral documents are themselves sources extensively referenced by other sites, legacy URLs should also be supported. Such support is trivially implemented via redirection in order to educate users.

* <kbd>https://suttacentral.net/mn1/en/sujato</kbd> &rarr; <kbd>https://suttacentral.net/en/sujato/mn1</kbd>

Web applications will typically not support all possible SuttaCentral References. In particular, ranges comprising multiple suttas may be difficult to represent with web applications designed for singular display of a sutta. Nevertheless, each SuttaCentral application must designate appropriate responses to arbitrary syntactically correct SuttaCentral References and Identifiers in their URLs, even if the appropriate response is simply to say "X is not supported".

### Examples
With the above syntax, we can now express the following in a **SuttaCentral Reference**:

* `an1.10-11` the last sutta in AN1.1-10 as well as the first sutta in AN1.11-20
* `an1.10:1,an1.11:0.1` the last three segments of AN1.1-10 as well as the first segment of AN1.11-20
* `an1.1:1.1--an1.5:1.3` all segments from AN1.1:1.1 through AN1.5:1.3, inclusive
* `an1.1:1.1--an1.5:1.3/en/sujato` all segments from AN1.1:1.1 through AN1.5:1.3, inclusive, as translated by Bhante Sujato in English

### Frequently Asked Questions

* **Can I search for a SuttaCentral Reference?** In general, yes. Our goal is to support the referencing, retrieval and display of segments and/or documents referenced. In specific contexts, it might not be possible to display some references with current implementations of particular SuttaCentral applications and/or web sites. Over time this will improve.