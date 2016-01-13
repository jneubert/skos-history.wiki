This Tutorial is intended for you, if you want to compare two or more versions of a SKOS vocabulary - may be as the publisher of this vocabulary, or as an independent user of the vocabulary.


### Requirements

- A SPARQL 1.1 compliant triple store (such as [Fuseki](https://jena.apache.org/documentation/fuseki2/)).
- For using the data loading script: An environment to execute bash scripts (any Linux should do, Cygwin may).


### Creating the version store

The bash script for loading the STW data and creating the interlinking triples according to the above concepts is available as [load_stw_versions.sh](https://github.com/jneubert/skos-history/blob/master/bin/load_stw_versions.sh). 

Please feel free to experiment, starting with the configuration for STW. If not available locally, the STW data is downloaded automatically. It should be possible to adapt the script for other SKOS vocabularies - contributions much appreciated.

