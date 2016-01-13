### Basic concepts

The approach is based on a set of graphs within a SPARQL 1.1 compliant endpoint.

- Each version of the vocabulary is loaded as a named graph. (The default graph, which by some SPARQL implementations is exposed as a superset of all named graphs, is used only for placing a SPARQL service description.)
- Deltas between the versions are computed via two SPARQL MINUS operations (ignoring blank nodes, which should not be essential to SKOS vocabularies). The resulting insertions and deletions triples for the delta are loaded as separate additional named graphs.
- A [skos-history ontology (sh:)](http://www.essepuntato.it/lode/owlapi/http://rdf-translator.appspot.com/convert/n3/xml/http://raw.github.com/jneubert/skos-history/master/skos-history.ttl) is introduced for interlinking versions and deltas, and the [dataset versioning ontology (dsv:)](http://www.essepuntato.it/lode/owlapi/https://raw.githubusercontent.com/JohanDS/Dataset-versioning--for-KOS-data-sets-/master/DataSetVersioning.owl) (by Johan De Smedt) is used for describing the versions themselves. The versions and deltas are interlinked as follows (within a separate version history graph, which in particular points to the current version):
  - {dsv:VersionHistorySet} dsv:currentVersionRecord {dsv:VersionHistoryRecord}
  - {dsv:VersionHistorySet} void:sparqlEndpoint <endpointURI>
  - The version history records are sequenced by:
    - {dsv:VersionHistoryRecord} xhv:prev {dsv:VersionHistoryRecord}
  - For each version history record:
    - {dsv:VersionHistoryRecord} dsv:hasVersionHistorySet {dsv:VersionHistorySet}
    - {dsv:VersionHistoryRecord} dc:date ... ; dc:identifier ...
    - {dsv:VersionHistoryRecord} dsv:isVersionRecordOf {dcterms:PhysicalResource}
    - {dsv:VersionHistoryRecord} sh:usingNamedGraph {sd:NamedGraph}
    - {dsv:VersionHistoryRecord} sh:hasDelta {sh:SchemeDelta}
  - and for each scheme delta:
    - {sh:SchemeDelta} sh:deltaFrom {dsv:VersionHistoryRecord}
    - {sh:SchemeDelta} sh:deltaTo {dsv:VersionHistoryRecord}
    - {sh:SchemeDelta} dcterms:hasPart {sh:SchemeDeltaInsertions}
    - {sh:SchemeDelta} dcterms:hasPart {sh:SchemeDeltaDeletions}
    - {sh:SchemeDeltaInsertions} dcterms:isPartOf {sh:SchemeDelta}
    - {sh:SchemeDeltaInsertions} sh:usingNamedGraph {sd:NamedGraph}
    - {sh:SchemeDeltaDeletions} dcterms:isPartOf {sh:SchemeDelta}
    - {sh:SchemeDeltaDeletions} sh:usingNamedGraph {sd:NamedGraph}

(The terms in curly braces denote an instance of the according class).

These concepts are illustrated here:

[[https://github.com/jneubert/skos-history/wiki/images/skos-history3.png]]

They are implemented in the examples below.


### Example Query

An RDF dataset as described above can be used to compute, for example, the inserted concepts for the current version through a SPARQL query:

```perl
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX dsv:     <http://purl.org/iso25964/DataSet/Versioning#>
PREFIX sd:      <http://www.w3.org/ns/sparql-service-description#>
PREFIX sh:      <http://purl.org/skos-history/>
PREFIX skos:    <http://www.w3.org/2004/02/skos/core#>
PREFIX xhv:     <http://www.w3.org/1999/xhtml/vocab#>

# identify concepts inserted with the current version

SELECT  ?concept ?prefLabel
WHERE
  { 
    # parameters
    VALUES ?versionHistoryGraph { <http://zbw.eu/stw/version> }

    # obtain the relevant graph names from the version history graph
    GRAPH ?versionHistoryGraph
      {
        # use the current version as default
        ?versionset dsv:currentVersionRecord ?currentVHR .

        # get the delta to the previous version
        ?currentVHR xhv:prev ?previousVHR .
        ?delta sh:deltaTo ?currentVHR .
        ?delta sh:deltaFrom ?previousVHR .

        # identify insertions and deletions parts/graphs
        ?delta dcterms:hasPart ?insertions .
        ?insertions a sh:SchemeDeltaInsertions .
        ?insertions sh:usingNamedGraph/sd:name ?insertionsGraph .
        ?delta dcterms:hasPart ?deletions .
        ?deletions a sh:SchemeDeltaDeletions .
        ?deletions sh:usingNamedGraph/sd:name ?deletionsGraph .
      }

    # for each inserted concept, a newly inserted prefLabel must exist ...
    GRAPH ?insertionsGraph
      { ?concept skos:prefLabel ?prefLabel }

    # ... and the concept must not exist in the previous version
    FILTER NOT EXISTS { GRAPH ?deletionsGraph
        { ?concept ?p [] }
    }

    # restrict output to a certain language
    FILTER ( lang(?prefLabel) = 'en' )
  }
ORDER BY ?concept
```

### Public SPARQL Endpoint for Experimenting

The above query should be executable through the example endpoint

**http://zbw.eu/beta/sparql/stwv/query**

which contains the published SKOS versions of [STW Thesaurus for Economics](http://zbw.eu/stw). A HTML [form for query input](http://zbw.eu/beta/sparql/stwv.html) is available. The endpoint is driven by (and the code published here was tested against) a Jena Fueseki 2 server. The code should be executable against other SPARQL 1.1 compliant servers. 

### More Queries

Further SPARQL queries are available at [here](https://github.com/jneubert/skos-history/tree/master/sparql) - contributions are welcome!

### Data Loading

The bash script for loading the STW data and creating the interlinking triples according to the above concepts is available as [load_stw_versions.sh](https://github.com/jneubert/skos-history/blob/master/bin/load_stw_versions.sh). 

It's based on:
- A SPARQL 1.1 compliant implementation (such as [Fuseki](http://jena.apache.org/documentation/serving_data/))
- [rdf.sh](https://github.com/seebi/rdf.sh), by Sebastian Tramp
- [rapper](http://librdf.org/raptor/rapper.html), by Redland

Please feel free to experiment. If not available locally, the STW data is downloaded automatically. It should be possible to adapt the script for other SKOS vocabularies - contributions much appreciated.

### Note

The method described here aims at versioned SKOS vocabularies. This includes vocabularies which are updated continuously (e.g., LCSH), *if* snapshots of the complete vocabulary can be taken and stored as files (e.g. every first of month), or are made available by the publisher (as it is the true for LCSH, too). It is not applicable to a continuous stream of vocabulary updates without the availability of such full snapshots.
