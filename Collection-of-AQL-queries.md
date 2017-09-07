## Simple Queries

```
/* return language object by key */
RETURN DOCUMENT('language', 'pi')
```

```
/* return all language objects */
FOR l IN language
    return l
```

```
/* return all language objects as a key: value mapping */
RETURN MERGE( /* Merges array of documents into one */
    FOR l IN language
        RETURN {[l.uid] : l} /* Set the key as the uid */
)
```

```
/* This query finds an ancestor of given type (i.e. language) it is rather fast*/
FOR entry IN 1..19 INBOUND @sutta_id root_edges
    FILTER entry.type == 'language'
    RETURN entry
``` 


## Insertion/update queries

```
/* This query creates edges between texts and their translations */
FOR sutta IN root
    FOR text IN html_text
        FILTER sutta.uid == text.uid
        INSERT {
            _from: sutta._id,
            _to: text._id,
            lang: text.lang
        } INTO text_edges
```

## Complex Queries

```
/* This query roughly produces the menu structure. */
FOR group IN grouping
    SORT group.num
    LET children = (
        FOR division IN 1..1 OUTBOUND group `root_edges`
        SORT division.num
        LET parents = MERGE(FOR category IN 1..1 INBOUND division `root_edges`
        RETURN {[category.type] : category})
        RETURN UNSET_RECURSIVE(MERGE(division, parents),  '_rev', '_id', '_key', 'num', 'grouping')
    )

    RETURN UNSET({name: group.name, uid: group.uid, children: children}, '_rev', '_id', '_key', 'num')
```

```
/* This query is essentially the parallels endpoint, calculating the parallels
   for a single sutta uid, and pulling in data from other collections
   such as available translations */

LET pairs = (FOR entry, edge IN 1..1 ANY @sutta_id relationship
    /* We need to make sure the uid in question is on the "left hand side" which requires a conditional swap */
    /* we should also note if we've performed this swap because sometimes direction matter */
    RETURN (edge._from == @sutta_id ? {from: edge.from, to: edge.to, _from: edge._from, _to: edge._to} :
                                    {from: edge.to, to: edge.from, _from: edge._to, _to: edge._from, inverted: true}))

FOR result IN pairs
    COLLECT from = result.from INTO right = {
        to: result.to,
        _to: result._to
    }
    RETURN {
        left: from,
        right: (FOR e IN UNIQUE(right)
                    FOR sutta IN root
                        FILTER e._to == sutta._id
                        /* Get the details like language for the parallel sutta */
                        LET categories = MERGE(
                            /* Traverse upwards to the top level category objects */
                            FOR entry2 IN 1..10 INBOUND sutta root_edges
                                FILTER entry2.type IN ['language', 'pitaka', 'sect']
                                RETURN {[entry2.type]: entry2.uid})
                        
                        /* Get the root text and translations */
                        LET texts = ( /* In AQL an "OUTER JOIN" is done using a subquery */
                            FOR text IN html_text
                                FILTER text.uid == sutta.uid
                                FILTER text.lang == @translation_lang OR text.lang == categories.language
                                RETURN {lang: text.lang, name: text.name}
                            )
                        /* Merge the categories into the object (so "language": "pi")
                           and the other details
                        */

                        RETURN MERGE(e, categories, {name: sutta.name,  texts: texts})
                )
    }
```




