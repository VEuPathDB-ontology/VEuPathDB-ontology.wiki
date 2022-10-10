Many terms in the VEuPathDB ontology follow common patterns in the way they are defined (both textually and axiomatically). Design pattern strategies are implemented to automate addition of these terms and to ensure the terms following a particular pattern have consistent axioms and annotations. They are implemented using [ROBOT templates](http://robot.obolibrary.org/template), which create modules to add to the development OWL file. These design patterns are represented below in the following images. The first image is the legend, which indicates how, for each design pattern image, the term being defined (bold) and the category of each entity in the axiom (color coding) are represented.

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/legend.png" height=12% width=12%></div>

### chebi_roles

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/chebi_roles.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/chebi_roles.owl)) links chemical entities (compounds or mixtures) to their roles (uses), which in VEuPath primarily include antibiotic and pesticide roles. These role terms are imported from the ChEBI ontology, where they are children of CHEBI:role, but BFO:role (rather than CHEBI:role) is the designated parent of these terms in the VEuPathDB ontology. That decision is tentative since [developers of COB and RO are attempting to resolve the issue of the two 'role' terms](https://github.com/oborel/obo-relations/issues/467).

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/chebi-roles.png" height=30% width=30%></div>

### clinical-chemistry-data

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/clinical-chemistry-data.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/clinical-chemistry-data.owl)) links measurement data from clinical laboratory tests to both the detected chemical compound and the specimen in which it was detected. Each term is linked to its chemical compound through the 'is about' relation, while the specimen type is identified through its parent, e.g. 'blood assay datum' imported from OBI.

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/clinical-chemistry-data.png" height=50% width=50%></div>

### diagnosis

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/diagnosis.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/diagnosis.owl)) links a diagnosis to a disease, disorder, or syndrome mentioned in the diagnosis. This design pattern places the term under one of the diagnosis subclasses [diagnosis at hospital admission](http://purl.obolibrary.org/obo/EUPATH_0000638) or [diagnosis at discharge](http://purl.obolibrary.org/obo/EUPATH_0000321) where applicable.

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/diagnosis.png" height=60% width=60%></div>

### insecticide_resistance

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/insecticide_resistance.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/insecticide_resistance.owl)) links each [insecticide concentration measurement datum](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/issues/77) to its unit of measurement.

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/insecticide-resistance.png" height=60% width=60%></div>

### presence_data

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/presence_data.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/presence_data.owl)) contains children of [presence of organism in specimen](http://purl.obolibrary.org/obo/EUPATH_0000762), which all have boolean values and indicate whether an organism was detected in a specimen by an assay, given the types of organism, assay, and specimen. As with the clinical-chemistry-data pattern, this pattern uses the 'is about' relation to link the identified organism, and also uses the is_specified_output_of relation to link the assay. This aspect of the design pattern separating the axioms provides more reasoning efficiency than indirectly linking the organism as the measurand in an assay. Similarly to the clinical-chemistry-data pattern, the specimen type is identified in an upper-level term.

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/presence-data.png"></div>

### protein_variant

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/protein_variant.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/protein_variant.owl)) links data about [genetic pesticide resistance](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/issues/97) to specific protein variants and wild types. 

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/protein-variant.png" height=30% width=30%></div>

### raw_data

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/raw_data.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/raw_data.owl)) is similar to the presence-data pattern, except the terms are children of 'organism identification data' and represent the output of an assay (such as the number of DNA copies from PCR) rather than boolean data.

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/raw-data.png"></div>

### symptom_duration

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/symptom_duration.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/symptom_duration.owl)) links time measurement data of the durations of symptom processes to the symptoms themselves.

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/symptom-duration.png" height=50% width=50%></div>

### threshold-cycle

This pattern ([template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/threshold-cycle.tsv)) ([module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/threshold-cycle.owl)) is for special cases of “raw data” terms that are specifically [threshold cycle values](http://purl.obolibrary.org/obo/STATO_0000190). Labels and definitions for these terms include the phrase "threshold cycle".

<div align="center"><img src="https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/diagrams/threshold-cycle.png"></div>

While most of the templates add axioms to terms that follow a design pattern, other templates serve only to annotate the terms. As examples, VEuPathDB has an **obsolete** [template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/obsolete.tsv) and [module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/obsolete.owl) to place deprecated terms and annotate them to provide reasons for deprecation and identify replacement terms where applicable, and the **display_labels** [template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/display_labels.tsv) and [module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/display_labels.owl) annotate terms with display labels on VEuPath websites. The **general** [template](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/templates/general.tsv) and [module](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/blob/master/src/ontology/modules/general.owl) adds one or more of various types of axioms to terms that do not follow a particular design pattern.