### Deprecation of VEuPathDB ontology term

VEuPathDB ontology is developed in supporting VEuPathDB databases, including [VEuPathDB genomics site](https://veupathdb.org/), [ClinEpiDB](https://clinepidb.org/) https://veupathdb.org/, and [microbiomeDB](https://microbiomedb.org/). When a term needed but not available in any OBO Foundry ontologies, it will be added in the VEuPathDB ontology. So, a term is deprecated only in two conditions:
1. The term is not used in any VEuPathDB databases any more;
2. The term is replaced by other OBO Foundry ontology term.

So, when we decide to deprecate a term, we need to make sure it is not used in any VEuPathDB sites or we find a replaced ontology term in other OBO Foundry ontologies.

When a term deprecated, we will move it from the [eupath_dev.owl](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/eupath_dev.owl) OWL file and add it in the [obsolete template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/obsolete.tsv) TSV file.

If the term is deprecated and replace with OBO Foundry ontology term, we need to associate the term with the replaced OBO Foundry ontology term IRI using [term replaced by](http://purl.obolibrary.org/obo/IAO_0100001).