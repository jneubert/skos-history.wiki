# Overview of use cases

Some priority is mentioned but without discussion. Let's review.

## Resource Changes

- Concept
  - New Concept (concept in new version, not in reference version)
  - Deprecated Concept (active concept in reference version, deprecated in new version)
    - Removed Concept (concept in reference version, not in new version)
- Collection _(Do we have different versions of a thesaurus which uses collections? - Joachim)_
_(Thesaurus Array in new YSO? - Johan)_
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

Label changes are relative to concept. A label may be with or without URI (i.e. skos or skos-xl).

- New Label
- Removed Label
- Changed Label (typical for prefLabel)
- Changed Notation (in classifications)

### Label relationship changes (low priority)

- New Label relationship
- Removed label relationship
