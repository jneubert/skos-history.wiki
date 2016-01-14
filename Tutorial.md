## Using skos-history

This Tutorial is intended for you, if you want to compare two or more versions of a SKOS vocabulary - may be as the publisher of this vocabulary, or as an independent user of it. This includes creating a "version store" which can be queried by [SPARQL](https://en.wikipedia.org/wiki/SPARQL).

If you just want to learn about the skos-history approach and experiment with queries on version differences, you may use the  [[public SPARQL endpoint with a pre-loaded version store|Versions-and-Deltas-as-Named-Graphs#public-sparql-endpoint-for-experimenting]] and according [[queries|Versions-and-Deltas-as-Named-Graphs#more-queries]].


### Requirements

- A SPARQL 1.1 compliant triple store (such as [Fuseki](https://jena.apache.org/documentation/fuseki2/)), accessible in read/write mode.
- For the data load script: An environment for executing bash scripts (any Linux should do, Cygwin may).


### Creating the version store

The steps to set up a SPARQL triple store for a dataset differ from implementation to implementation, and are here considered out of scope (for Fuseki see the [docs](https://jena.apache.org/documentation/fuseki2/fuseki-configuration.html)).

When the triple store with an empty dataset is functional, the version data can be loaded. The bash script for the loading itself, for creating the version diffs and the version history graph|Versions-and-Deltas-as-Named-Graphs with the interlinking triples is available as [load_versions.sh](https://github.com/jneubert/skos-history/blob/master/bin/load_versions.sh). The load script creates a "version store" which implements the [[basic concepts|Versions-and-Deltas-as-Named-Graphs#basic-concepts]] of skos-history.

#### Config file

It requires a dataset-specific config file, which describes where the version files can be found, and which endpoints can be used for loading and querying the data. As an example, the `yso.config` for the General Finnish Ontology (YSO) is given here ([source](https://github.com/jneubert/skos-history/blob/master/bin/yso.config)):

```
DATASET=yso
BASEDIR=/home/sinpessa/tunk/skos-history-yso
FILENAME=yso-skos.ttl
VERSIONS=(20150102 20150128 20150129)
SCHEMEURI='http://www.yso.fi/onto/yso/'

ENDPOINT=http://sparql.dev.finto.fi/skos-history
PUT_URI=$ENDPOINT/data
UPDATE_URI=$ENDPOINT/update
QUERY_URI=$ENDPOINT/sparql
```

The file is sourced (executed as bash code) by the load script. The variables are defined and used as follows:

Variable  | Use
----------|----
DATASET   | A short name for the SKOS dataset.
BASEDIR   | Base directory for the location of the version files to load.
FILENAME  | File name for all version files. (Turtle syntax is expected for the content).
VERSIONS  | List of version identifiers, in order from the oldest version to the current one. The identifiers must not include white space, they may be version numbers following any convention, or may be derived from dates. The version files are expected by the load script under the full path `$BASEDIR/$VERSION/$FILENAME`. The version identifiers are also used as part of the version and delta graph names. (For an example on how the version identifiers can be obtained dynamically, see [here](https://github.com/jneubert/skos-history/blob/master/bin/allars.config)).
SCHEMEURI | The URI of the skos:ConceptScheme for the dataset.
ENDPOINT  | _Introduced here as a base URI within the config file (not used by the load script)._
UPDATE_URI| URI for a SPARQL Update endpoint.
PUT_URI   | URI for an endpoint supporting the SPARQL Graph Store protocol.
QUERY_URI | URI for a SPARQL Query endpoint. `$QUERY_URI` may be publicly accessible, whereas that would not be recommended for `$UPDATE_URI` and `$PUT_URI`.

The endpoint URIs follow the Fuseki conventions; for [Sesame](http://rdf4j.org/), see an example [here](https://github.com/jneubert/skos-history/issues/16).

Further [config files for other datasets](https://github.com/jneubert/skos-history/tree/master/bin) are availible as examples.

#### Actual loading

After creating the dataset-specific config file, it should be possible the load the data by calling:

    ./load_versions.sh -f {configfile}

The load script creates deltas between every consecutive version (as determined by the sequence of identifiers in $VERSIONS), and, additionally, deltas between every version and the current one. The URI for the version history set is constructed as `$SCHEMEURI/version`, which is used as the base URI for version and delta graph names. (See the [[querying section|Tutorial#Querying-the-version-store]] of this tutorial on how to inspect the created data structures.)


#### Additional tuning

TODO (how to extract version dates from the data?)

### Querying the version store

TODO

### Contributing

TODO

