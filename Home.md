# TextMining-LODeXporter

The LODeXporter is a GATE component that can export NLP annotations directly to a triplestore, with configurable vocabularies, for use in LOD applications. 

## Compiling

To compile LODeXporter, you need a JDK (min. version 8), ant, and ivy. The default `ant` target generates the plugin, `LODeXporter.jar`, as well as the Javadoc documentation. The `ant test` target runs the JUnit tests.

## Using

Load the LODeXporter PR through GATE's plugin manager. When creating a new PR, you can set the following parameters:

* **Initialization Parameters:**
   + `mappingFile`: The file containing the RDF mapping rules for transforming annotations to triples
   + `rdfStoreDir`: The triplestore containing the RDF mapping rules for transforming annotations to triples
       + **Note:** you cannot set both `mappingFile` and `rdfStoreDir`, the first is for file-based import/export, the second for TDB-based rule import/triple export
   + `subjectMappingSparql`: The SPARQL query applied on the mapping rules to obtain all rules used for exporting GATE annotation types to triple subjects
   + `propertyMappingSparql`: The SPARQL query applied on the mapping rules to obtain all rules used for exporting GATE annotation features to triple properties and objects/literals
   + `relationMappingSparql`: The SPARQL query applied on the mapping rules to obtain all rules used for exporting relations between GATE annotations
* **Run-Time Parameters:**
    + `inputASName`: the AnnotationSet to export
    + `customURI`: customURI
    + `exportFilePath`: output file for triples (when not using TDB-based export, see `rdfStoreDir` above)