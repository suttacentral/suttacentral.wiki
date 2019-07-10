This document describes the sorting strategy

*It should be noted there is no generally defined standard for "natural sort" implementation. Applications may implement a natural sort but the exact rules used are arbitrary, except to the extent that numbers are treated as numbers rather than a bunch of characters.*

Generally ids are sorted using Python's default sorting strategy, for this we need to understand what a tuple is, a tuple is a collection of values, for example an id like "1.1" could be represented as the tuple `(1, 1)`, and an id "1.2.4" as `(1, 2, 4)`, this transformation between the id and the tuple used for sorting is arbitrary and applied by a function, in this case the function is simply "split by `.`", while the function is arbitrary it is nice if it is logical.

Tuples are sorted by comparing their values from left to right:
```
(1, 1) 
(1, 2) <- the leftmost value is the same, so compare the next leftmost value
(2, 1) <- compare the leftmost values
(2, 2)
```
For example you could imagine sorting them by an algorithm saying "first sort by the leftmost value, then within tuples of the same leftmost value, sort by the next leftmost value, and so on".


We also need to consider comparing tuples of different lengths:

```
(1, 1)
(1, 1, 1)
```

In this case something is always bigger than nothing, that is to say there is no way to make `(1, 1, x)` smaller than `(1, 1)` regardless of the value of `x`, that is to say the sort order for tuples works as follows:

```
(1, 1)
(1, 1, -1) <- even a negative number is bigger than nothing at all
(1, 1, 1)
```

Of course it is possible to fudge things by changing the function used to generate the tuple to pad with zeros, for example treating `1.1` as `(1, 1, 0)`, if all ids are zero-padded then the sort order becomes:

```
(1, 1, -1)  1.1.-1
(1, 1, 0)   1.1    <- 0 is larger than a negative number
(1, 1, 1)   1.1.1
```

It would also be possible to make 1.1.0 smaller than 1.1 by padding with an infinitesimal value such as 0.0001,

```
(1, 1, 0)          1.1.0
(1, 1, 0.0001)    1.1
```

It is also possible to perform less straightforward manipulations on how the id becomes a tuple, say for example we want to use `^` as symbol meaning "insert before", and we have the ids: `1.1, 1.1^1, 1.1^2`, under the normal rules something is always bigger than nothing, but we can apply a function which causes the `^` to do something different. We could use a function which says "if there's a ^, then subtract 0.5, then add the number following the ^ divided by 10000

```
1.0 => (1, 0)
1.1^1 => (1, 0.5001)
1.1^2 => (1, 0.5002)
1.1 => (1, 1)
```

As mentioned earlier, the function used for transforming an id into the tuple used for sorting can be entirely arbitrary, but it should be as straightforward and intuitive as possible. It is worth noting that sorting in Python is generally easier than other languages, though the same sorting algorithm can be replicated in other languages like Javascript.


To summarize, in general in the python sorting scheme the principle is that "something is always bigger than nothing", however it is possible by using *padding* and other manipulations that something is treated as less than nothing.