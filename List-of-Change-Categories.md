# Overview

Some priority is mentioned but without discussion. Let's review.

Two general requirements:

1. We should support (or at least: not prohibit) restricting change reports according to certain conditions. E.g., "show me all added concepts, but only if they have a certain top concept" ([expample query](https://github.com/jneubert/skos-history/blob/master/sparql/added_concepts_with_top_concepts.rq), which could be used for filtering, and [result](http://zbw.eu/beta/sparql/stwv/query?query=PREFIX+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+owl%3A+++++%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%0D%0APREFIX+rdf%3A+++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+sh%3A++++++%3Chttp%3A%2F%2Fraw.github.com%2Fjneubert%2Fskos-history%2Fmaster%2Fskos-history.ttl%2F%3E%0D%0APREFIX+skos%3A++++%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0A%0D%0A%23+identify+concepts+inserted+with+a+certain+version%0D%0A%0D%0ASELECT++%3FtopLabel+%3FprefLabel+%3Fconcept%0D%0AWHERE%0D%0A++{+%0D%0A++++%23+fixed+version%2C+will+be+parameter+or+current+version%0D%0A++++BIND%28%3Chttp%3A%2F%2Fzbw.eu%2Fstw%2Fversion%2F8.10%3E+AS+%3Fversion%29%0D%0A%0D%0A++++GRAPH+%3Fversion%0D%0A++++++{+%0D%0A++++++++%23+this+assumes+that+only+one+delta+to+a+prior+version+exists%0D%0A++++++++%23+%28not+multiple%2C+overlapping+deltas!%29%0D%0A++++++++%3Fdelta+sh%3AdeltaTo+%3Fversion+.%0D%0A%0D%0A++++++++%23+identify+insertions+and+deletions+parts%2Fgraphs%0D%0A++++++++%3Fdelta+dcterms%3AhasPart+%3Finsertions+.%0D%0A++++++++%3Finsertions+rdf%3Atype+sh%3ASchemeDeltaInsertions+.%0D%0A++++++++%3Fdelta+dcterms%3AhasPart+%3Fdeletions+.%0D%0A++++++++%3Fdeletions+rdf%3Atype+sh%3ASchemeDeltaDeletions%0D%0A%0D%0A++++++++%23+for+each+inserted+concept%2C+a+%28newly+inserted%29+prefLabel+must+exist+...%0D%0A++++++++GRAPH+%3Finsertions%0D%0A++++++++++{+%3Fconcept+skos%3AprefLabel+%3FprefLabel+}%0D%0A%0D%0A%0D%0A++++++++%23+...+without+any+prefLabel+deleted+for+this+concept%0D%0A++++++++FILTER+NOT+EXISTS+{GRAPH+%3Fdeletions%0D%0A++++++++++++{+%3Fconcept+skos%3AprefLabel+[]+}%0D%0A++++++++}%0D%0A++++++}%0D%0A++++%3Fconcept+skos%3Abroader%2B+%3FtopConcept+.%0D%0A++++%3Fscheme+skos%3AhasTopConcept+%3FtopConcept+.%0D%0A++++%3FtopConcept+skos%3AprefLabel+%3FtopLabel+.%0D%0A++++FILTER+%28lang%28%3FprefLabel%29+%3D+%27en%27+%26%26+lang%28%3FtopLabel%29+%3D+%27en%27%29%0D%0A++}%0D%0AORDER+BY+%3FtopLabel+%3FprefLabel%0D%0A&default-graph-uri=&output=xml&stylesheet=..%2Fxml-to-html-links.xsl)). Or: "Restrict results to added concepts, which are subconcepts of concepts already having a matching relationship to concepts of another ontlogy" (the "interesting" hierarchy-changed concepts in the MUTU paper)

2. We should support (or at least: not prohibit) change reports between arbitrary versions.

## Resource Changes

- Concept
  - New Concept (concept in new version, not in reference version) (priority: high)
  - Deprecated Concept (active concept in reference version, deprecated in new version) (priority: high)
    - Removed Concept (concept in reference version, not in new version) (priority: high)
- Collection _(Do we have different versions of a thesaurus which uses collections? - Joachim)_
_(Thesaurus Array in new YSO? - Johan)_ _(@Sini: Could you check for YSO? - Joachim)_ _(Thesaurus arrays are used in YSO) - Sini)_
  - New Collection (collection in new version, not in reference version)
  - Removed Collection (collection in reference version, not in new version)
- Compound equivalence (priority: optional) - Could be based on ordered list of sequences.  Each sequence is an ordered list of labels: split-NPT, PT1, PT2, ...
  - New Compound equivalence
  - Removed Compound equivalence

## Object Relationship Changes

It may be critical to differentiate relationships binding concepts (or collections) in one schema and relationships binding concepts and collections in different schema. (Cfr YSO case.)

- Change semantic relation (BT, NT, RT, matching)
  - New Relation
  - Removed Relation
- Change collection membership
  - New member
  - Removed member
  - Change member ordered list (low priority)
- Add concept - subordinate array relationship
- Remove concept - subordinate array relationship

##KOS changes

### Concept Changes

_(perhaps these could be considered as resource changes (above) - Joachim)_
_(Would be resource change but with "thesaurus-change" specific relationships for merge and split - Johan)_

- Merged Concepts
- Split Concepts

### Label Change

Label changes are relative to concept. A label may be with or without URI (i.e. skos or skos-xl). _Should label changes be grouped by language?_ _Yes. Developers might be in charge of only one of the languages or only the changes in the "main language" of the KOS triggers changes. - Sini_

- New Label (priority: high)
- Removed Label (priority: high)
- Changed Label (typical for prefLabel) (priority: high)
- Changed Notation (in classifications) (priority: high)
- Moved altLabel (from one concept to another - this may indicate some kind concept drift, or concept split if the latter is a new concept)

### Label relationship changes (low priority)

_@Johan: Could you give an example of this? - Joachim_

- New Label relationship
- Removed label relationship

## Note changes

_Is maybe of low priority, because, in my experience, scope and history notes do not change that much over time. However, if they do, it could be very helpful to have some word-level highlighting of what has changed._ _I think just recognising these changes would be of high priority (with the brushing up of YSO there are quite many of these). The word-level hilighting would be nice to have, but low priority. -Sini_ 

- New Scope/History/Editorial Note
- Changed Scope/History/Editorial Note (may be quite impossible to state when notes are plain literals)
- Removed Scope/History/Editorial Note
