The approach is based on a set of graphs within a SPARQL 1.1 compliant endpoint.

### Basic concepts

- The current version of the vocabulary is loaded as the default graph.
- Each version of the vocabulary is loaded as a named graph.
- Deltas between the versions are computed based on files.
- For each delta, the inserstions and deletions for this delta are loaded as separate named graphs.
- For describing versions and deltas, a [skos-history ontology](https://github.com/jneubert/skos-history/blob/master/skos-history.ttl) (sh) is introduced.
- The versions and deltas are interlinked as follows (TODO: improve notation):
  - {skos:Scheme} dcterms:hasVersion {sh:SchemeVersion}
  - {sh:SchemeVersion} dcterms:isVersionOf {skos:Scheme}
  - {sh:SchemeVersion} sh:hasDelta {sh:SchemeDelta}
  - {sh:SchemeDelta} sh:deltaFrom {sh:SchemeVersion}
  - {sh:SchemeDelta} sh:deltaTo {sh:SchemeVersion}
  - {sh:SchemeDeltaInsertions} dcterms:isPartOf {sh:SchemeDelta}
  - {sh:SchemeDeltaDeletions} dcterms:isPartOf {sh:SchemeDelta}
  - {sh:SchemeDelta} dcterms:hasPart {sh:SchemeDeltaInsertions} 
  - {sh:SchemeDelta} dcterms:hasPart {sh:SchemeDeltaDeletions}

### Example Query

This setup can be used to compute, for example, the inserted concepts for an upgrade from one version to another through a SPARQL query:

```yaml
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX owl:     <http://www.w3.org/2002/07/owl#>
PREFIX rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX sh:      <http://raw.github.com/jneubert/skos-history/master/skos-history.ttl/>
PREFIX skos:    <http://www.w3.org/2004/02/skos/core#>

# identify concepts inserted with a certain version

SELECT  ?s ?prefLabel
WHERE
  {
    # fixed version, will be parameter or current version
    BIND(<http://zbw.eu/stw/version/8.10> AS ?version)

    GRAPH ?version
      {
        # this assumes that only one delta to a prior version exists
        # (not multiple, overlapping deltas!)
        ?delta sh:deltaTo ?version .

        # identify insertions and deletions parts/graphs
        ?delta dcterms:hasPart ?insertions .
        ?insertions rdf:type sh:SchemeDeltaInsertions .
        ?delta dcterms:hasPart ?deletions .
        ?deletions rdf:type sh:SchemeDeltaDeletions

        # for each inserted concept, a (newly inserted) prefLabel must exist ...
        GRAPH ?insertions
          { ?s skos:prefLabel ?prefLabel }


        # ... without any prefLabel deleted for this concept
        FILTER NOT EXISTS {GRAPH ?deletions
            { ?s skos:prefLabel [] }
        }
      }
  }
ORDER BY ?s
```

### Public SPARQL Endpoint for Experimenting

The above query should be executable through the **public example endpoint**

**http://zbw.eu/beta/sparql/stwv/query**

which contains the published SKOS versions of [STW Thesaurus for Economics](http://zbw.eu/stw). A [HTML form for query input](http://zbw.eu/beta/sparql/stwv.html) is available.

### More Queries

Further SPARQL queries are available at [here](https://github.com/jneubert/skos-history/tree/master/sparql). Contributions are welcome!

### Data Loading

The bash script for loading the STW data and creating the interlinking triples according to the above description is available as [load_stw_versions.sh](https://github.com/jneubert/skos-history/blob/master/bin/load_stw_versions.sh). 

It's based on:
- [Fuseki](http://jena.apache.org/documentation/serving_data/), part of the Apache Jena project
- [rdf.sh](https://github.com/seebi/rdf.sh) by Sebastian Tramp
- [rapper](http://librdf.org/raptor/rapper.html) by Redland

Please feel free to experiment. If not available locally, the STW data is downloaded automatically. It should be possible to adapt the script for other SKOS vocabularies - contributions much appreciated.

### Note:

The method described here aims at versioned SKOS vocabularies. This includes vocabularies which are updated continuously (e.g., LCSH), *if* snapshots of the complete vocabulary can be taken and stored as file (e.g. every first of month), or are made available by the publisher (as it is the true for LCSH, too). It is not applicable to a continuous stream of vocabulary updates without the availability of such full snapshots.
