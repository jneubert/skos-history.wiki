The use cases for this project are

* support human indexers in adapting to the new version (the classical use case)
* support human maintainers of vocabulary mappings
  * upper level ontology vs. domain ontology (see Sini's MUTU paper)
  * two vocabularies w/o a hierarchical relation
* vocabulary-based automatic indexing

Below there is more information about the use cases' assumptions, requirements, wishes and special notes.

# Human Indexer Adapting to the New Version

Background/Situation
* (Human) indexers need to know what changes has been done between the versions
* Indexers start to know the KOS by heart after some time and "know" which word do/don't exist in the vocabulary

Challenges:
* how to help the indexers to update their knowledge of the vocabulary
* how to make the change list informative
* how to visualize if a bunch of changes has been happened near to each other (= the changes might be connected)

# Human Maintainer of a Vocabulary Mapping

Not all of the changes in the changed vocabulary are interesting for the mapping maintainer.

The formats of mappings _are there more ways?_:
* inside the vocabulary
  * e.g. a RDF triple, where the subject and object are from different vocabularies

_ToThink: does the "adaptation direction" affect what changes are listed/interesting_


## Upper-level ontology vs. domain ontology

_Below is a list of assumptions that have been in the ontologies that I have used in the MUTU tool. They can serve as a starting point; please add/remove assumptions._

Assumptions:
* The upper-level ontology is a general ontology (= containing a large amount of general concepts)
* There are a bunch of domain ontologies linked to the upper-level ontology
* The domains of domain ontologies can be specific, e.g. linguistics
* The domain ontologies adapt to the changes of the upper-level ontology but not vice versa
  * The upper-level ontology is thus a "dominant ontology" for its domain ontologies
* The domain ontology connects to the upper-level ontology via hierarchical and equivalence relations
* Not all of the changes in the upper-level ontology are relevant for the domain ontology
  * If the concept for "elephant" is changed, it most likely is not relevant for a domain ontology of linguistics

_write about the interestingness of changes_




## Any two linked vocabularies




# Vocabulary-based Automatic Indexing
