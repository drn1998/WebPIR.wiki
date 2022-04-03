There are some things to consider when writing SPARQL queries that are meant to answer questions in a PIR-friendly way. This article assumes knowledge on SPARQL (there are plenty of good tutorials, but its also a matter of practice, it will take a few days to weeks!).

## Use OPTIONAL
If you are requesting a table of, for example, all mathematicians with date of birth and date of death, this will exclude all living mathematicians. Maybe you are looking for a deceased mathematician, but you should still question if there is a reason to make that obvious (you try to provide as little information as necessary!)

The OPTIONAL keywords indicates that a field shall be kept empty if no data is available (instead of leaving out the entire record).


This request will only return mathematicians with an existing (and therefore known!) date of birth and death:

```
SELECT ?itemLabel ?born ?died WHERE {
  ?item wdt:P31 wd:Q5 .
  ?item wdt:P106 wd:Q170790 .
  ?item wdt:P569 ?born .
  ?item wdt:P570 ?died

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
} ORDER BY ?itemLabel
```

This request will return all mathematicians and present the date of birth and death if recorded:

```
SELECT ?itemLabel ?born ?died WHERE {
  ?item wdt:P31 wd:Q5 .
  ?item wdt:P106 wd:Q170790

  OPTIONAL { ?item wdt:P569 ?born }
  OPTIONAL { ?item wdt:P570 ?died }

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
} ORDER BY ?itemLabel
```

## Avoid links/well-known
Sometimes, a result might include long, annoying links (especially messing up tables) instead of data. We can force to only get fields that contain a value, but exclude any mere metadata:

```
SELECT ?itemLabel ?born ?died WHERE {
  ?item wdt:P31 wd:Q5 .
  ?item wdt:P106 wd:Q170790

  OPTIONAL { ?item wdt:P569 ?born . bind(if(wikibase:isSomeValue(?born),"",?born) as ?born) }
  OPTIONAL { ?item wdt:P570 ?died . bind(if(wikibase:isSomeValue(?died),"",?died) as ?died) }

  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
} ORDER BY ?itemLabel
```

The important part here is `bind(if(wikibase:isSomeValue(?born),"",?born) as ?born)` which only includes the field if there is a concrete value.