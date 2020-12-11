One of the famously hard problems in computer science. Here are my recommendations.

## Call it something meaningful and memorable

We have short descriptions of text. We could have called them `description`. But we called them "[blurb](https://www.merriam-webster.com/dictionary/blurb)". It's easy to remember and unique. 

## Call it by the same name

As a rule, things should have the same name at the beginning, the middle, and the end. That way you can always peek at it and know what it is, where it came from, and where it is going.

For example, in bilara-data we have `root`, `translation`, `reference`, etc. the same names are given to the fields in the API, and they are also the CSS class names. You can look in the browser inspector, see the class name on the span, and know exactly where it came from.

## If you don’t understand immediately what something is, neither will others

Avoid generic and unclear names. Ask yourself, if I was looking at this with fresh eyes, would I immediately understand what it is? If you are unsure, ask someone.

What is `display_num`? Umm, a number that is displayed, I guess. What is `child_range`? The range of the child!

## Bad names are like stubborn stains: bleach them out!

Applications come and go, bad naming conventions remain. Get in there and make sure they are completely gone. Search and double-search the entire codebase until you are 100% sure the old terms are gone from everywhere. If you don't take the time to do that now, someone else (probably me!) will have to do it later.