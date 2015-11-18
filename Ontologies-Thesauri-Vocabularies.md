(mentioning not-so-common features used)

- [YSO](https://github.com/jneubert/skos-history/wiki/YSO)

- [STW Thesaurus for Economics](http://datahub.io/dataset/stw-thesaurus-for-economics)
  - Existing [versions as RDFa](http://zbw.eu/stw/versions) and downloadable files (http://zbw.eu/stw/versions/8.04/download, resp. http://zbw.eu/stw/versions/latest/download)
  - Concept and scheme URIs are redirected to the current versions RDFa page in the preferred user language (http://zbw.eu/stw/descriptor/14608-4 redirects to http://zbw.eu/stw/versions/8.10/descriptor/14608-4/about.de.html)
  - Deprecated concepts (merged into others - e.g., http://zbw.eu/stw/descriptor/12257-3)
  - Concept subtypes (e.g, http://zbw.eu/namespaces/zbw-extensions/Descriptor) (special treatment for these should be considered out of scope here)
  - Systematic part (classification of descriptors, using notations)
  - special notes http://zbw.eu/namespaces/zbw-extensions/useInsteadNote (blank nodes should be considered out of scope here)

- [TheSoz Thesaurus for the Social Sciences](http://datahub.io/dataset/gesis-thesoz)
  - Versions are published as file (only the current version on the web)
  - SKOS-XL
  - Compound equivalence

- Finnish General Thesaurus YSA
  - Traditional thesaurus structure, plain SKOS
  - dct:created and dct:modified timestamps for every concept
  - some predecessor/successor links between concepts expressed using [RDA Unconstrained](http://www.rdaregistry.info/Elements/u/) properties
  - Finnish language labels only
  - SKOS mapping links to Allärs and (in recent versions) YSO

- Allärs
  - Swedish language counterpart of YSA, almost 1:1 equivalence (there are a few exceptions)
  - same structure as YSA
  - SKOS mapping links to YSA and (in recent versions) YSO

