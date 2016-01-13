This Tutorial is intended for you, if you want to compare two or more versions of a SKOS vocabulary - may be as the publisher of this vocabulary, or as an independent user of it. This includes creating a "version store" which can be queried by [SPARQL](https://en.wikipedia.org/wiki/SPARQL).

If you just want to learn about the skos history approach and experiment with queries on version differences, you may use the [public SPARQL endpoint with a pre-loaded version store](https://github.com/jneubert/skos-history/wiki/Versions-and-Deltas-as-Named-Graphs#public-sparql-endpoint-for-experimenting) and according [[queries|Versions-and-Deltas-as-Named-Graphs#more-queries]]).


## Requirements

- A SPARQL 1.1 compliant triple store (such as [Fuseki](https://jena.apache.org/documentation/fuseki2/)), accessible in read/write mode.
- For the data loading script: An environment for executing bash scripts (any Linux should do, Cygwin may).


## Creating the version store

The bash script for loading the STW data and creating the interlinking triples according to the above concepts is available as [load_versions.sh](https://github.com/jneubert/skos-history/blob/master/bin/load_versions.sh). 

Please feel free to experiment, starting with the configuration for STW. If not available locally, the STW data is downloaded automatically. It should be possible to adapt the script for other SKOS vocabularies - contributions much appreciated.

