Pluralization

In the rare case where correct pluralization is required the root string will contain the variable `{smart_count}`.
A special multi-line string should be written containing one plural group per line as follows:

```
ONE {smart_count} parallel
OTHER {smart_count} parallel
```

The value of smart_count will be used to select the appropriate line. The possible rules, depending on the language, can include ZERO, ONE, TWO, FEW, MANY, OTHER. For the rules for your localization please refer to https://unicode-org.github.io/cldr-staging/charts/37/supplemental/language_plural_rules.html you want to find your locale and check the rules under "cardinal".

To be quite clear, you should translate the root (english) entry using the number of lines required for your locale. For example in Chinese that would be just one line (OTHER), for French it would be 3 lines (ZERO, ONE, OTHER).

# Special Cases

Note that the "OTHER" rule will be used as a fallback if a rule is omitted and you do not have to use plural forms if either the sentence or your locale does not need them. 

```
Mary has {smart_count} sheep
```

Is equivalent to:
```
OTHER Mary has {smart_count} sheep
```

# Including Numbers

You may include literal numbers if you deem it appropriate and do not need {smart_count} to be in every sub string. Literal numbers take precedence over named rules.
```
0 No parallels
ONE Just one parallel
OTHER Lots of parallels
```

That would be legal, but please don't be too clever :-).

# Non-complying lines will be ignored

```
No parallels
OTHER {smart_count} parallels
```

Only the "OTHER" line would be recognized, the first line would simply be ignored.

# Not Supported

Presently individual substrings can not be multi-line within a `{smart_count}` localization string as every substring must be one line. If there is demand, this could be changed, likely by using indentation. In general though, we would prefer if these special cases are short sentences.

At present the Bilara localization scheme does not support substring selection on the basis of genders, ordinal or any basis other than plurality. Were this to be implemented it would likely be done using the equivalent of `{smart_count}` (e.g. `{smart_ordinal}`)


