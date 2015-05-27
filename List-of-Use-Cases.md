(derived from [#2](https://github.com/jneubert/skos-history/issues/2))

The use cases for this project are

* support human indexers in adapting to the new version (the classical use case)
* support human indexers (and supporting applications) in re-indexing large sets
* support human maintainers of vocabulary mappings
  * upper level ontology vs. domain ontology (see Sini's MUTU paper)
  * two vocabularies w/o a hierarchical relation
* support human maintainer of a derived vocabulary
* User (Agent) = indexing software: vocabulary-based automatic indexing
* User (Agent) = searching software: (possibly federated) search extension based mapped vocabularies or versions

Below there is more information about the use cases' assumptions, requirements, wishes and special notes.


# Adaption of Subject Indexing to a New Version

Background/Situation
* (Human) indexers need to know what changes has been done between the versions
* Indexers start to know the KOS by heart after some time and "know" which word do/don't exist in the vocabulary

Challenges:
* how to help the indexers to update their knowledge of the vocabulary
* how to make the change list informative
* how to visualize if a bunch of changes has been happened near to each other (= the changes might be connected)


# Re-indexing Large Sets of Already Indexed Items

With the publication of a new version, existing indexed collections may get partially out of sync with the vocabulary. Therefore, changes in the vocabluary need to be applied to already indexed collections.

Re-indexing can be done automatically in some cases:

* concept merges
* skos:prefLabel changes
* ...

In some cases, however, human judgement is required for re-indexing:

* (explicit) concept splits
* new concepts, for which items may already exist in the collection


# Maintanance of a Vocabulary

A drill-down to some part of the vocabulary, possibly accross multiple versions, and a drill-down to the history of a single concept (in all known versions) could be helpful.

The vocabulary developers need to know that they have gone through all of the changes and be able to keep track of their progress in viewing change lists.


# Maintenance of a Vocabulary Mapping

Not all of the changes in the changed vocabulary are interesting for the mapping maintainer.

The formats of mappings _are there more ways?_:
* inside the vocabulary
  * e.g. a RDF triple, where the subject and object are from different vocabularies. _Requires to know for every concept the concept scheme it belangs to, e.g. use skos:inScheme on concepts.  This is advised but not mandatory in SKOS nor in iso-thes (ISO 25964)_
* independently maintained mapping file/application/endpoint (may be by interested 3rd party)

_ToThink: does the "adaptation direction" affect what changes are listed/interesting_

## Upper-level ontology vs. domain ontology

_Below is a list of assumptions that have been in the ontologies that I have used in the MUTU tool. They can serve as a starting point; please add/remove assumptions._

Assumptions:
* The upper-level ontology is a general ontology (= containing a large amount of general concepts) _Is the 'large' amount of concepts an assumption or is the 'upper' level an assumption?_
* There are a bunch of domain ontologies linked to the upper-level ontology
* The domains of domain ontologies can be specific, e.g. linguistics
* The domain ontologies adapt to the changes of the upper-level ontology but not vice versa
  * The upper-level ontology is thus a "dominant ontology" for its domain ontologies
* The domain ontology connects to the upper-level ontology via hierarchical and equivalence relations
* Not all of the changes in the upper-level ontology are relevant for the domain ontology
  * If the concept for "elephant" is changed, it most likely is not relevant for a domain ontology of linguistics
* _To think: Are there or are there no mappings between domain specific KOS?  I assumed that could be possible. What is best practice?_


_write about the interestingness of changes_
* Some thesauri, subject registers, ... only allow leaf nodes to be used for tagging content.  If this is the case, can we assume it should be explicitly known by tools used for calculating impact of changes in mapped KOS.

## Any two linked vocabularies

_Rough thoughts_

* Vocabularies from different domains may partly overlap, so for a majority of concepts from both vocabularies no mappings may exist.
* With any new version of one of the vocabularies, this _may_ be reconsidered (newly introduced concepts may match existing ones in the other vocabulary, newly introduced altLabels may expose matching concepts).
* Maintenance cycles for mappings are often quite different from vocabulary version lifecycles.
* It is desirable to identify a subset of change types which can be applied automatically to mappings.


# Maintenance of a Derived Vocabulary

Sometimes an organisation makes use of some subset of a vocabluary maintained by another body, for the special purposes of the organisation. To adapt better to these purposes, the original vocabulary is changed or extended (e.g., with changed skos:prefLabels, or with specialized sub-concepts). We consider this a derived vocabulary (and not a version of the original vocabulary). Maintainers of such vocabularies may want to re-align the derived vocabulary with new versions of the original one. As this normally don't happen with each new version of the original vocabulary, deltas from the "branching point", which may span multiple versions, would be desirable. Additionally, it would be helpfull if a list of changes could be restricted to some subject area.


# Vocabulary-based Automatic Indexing

_Depends of course strongly on the approach and software interfaces of the automatic indexing software. If not somebody knowledgable in this domain steps in, we should just presume that a generic unambiguous and machine-readable format should be helpful for this use case._


# Mapped vocabulary based (federated) Search

_Same as above._
