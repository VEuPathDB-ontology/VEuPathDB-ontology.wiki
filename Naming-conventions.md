This page describes naming conventions to consistently label and define terms that follow a pattern and, rather than being added to the ontology through a ROBOT template, are added directly to the eupath_dev.owl file.

### Sites:
_"location (of) …"_ begins labels for terms that specify where some process occurs; BFO:site is their parent.

Example: 'location of specimen collection'

### Information:
_"information on …"_ begins labels for terms that have 'information content entity' as their immediate parent; the labels then describe what the information represents. Boolean information terms are an exception.

Example: 'information on cause of death'

### Boolean information:
_"indicator…"_ begins labels for Boolean information items that indicate whether some material entity was detected, some process was completed, etc. Defintions begin with "An information content entity indicating…".

Example: 'indicator of enrollment timing'

### Diagnoses:
_"diagnosis (of)"_ begins labels for terms specifying a diagnosis.

Example: 'diagnosis of anemia at patient discharge'

### Counts:
_"number of …"_ begins labels for terms describing how many instances of an entity are present; STATO:count is their parent.

Example: 'number of Anopheles collections'

### Time measurement data:
Some class labels begin with phrases used to identify common cases of time measurement data, as follows:

<div align="center">

beginning of label | type of time data represented | example class
-- | -- | --
_duration of_ | duration of a process | 'duration of diarrhea'
_date (of)_ | calendar date | 'date of hospital admission'
_time (of)_ | point in time ([zero-dimensional temporal region](http://purl.obolibrary.org/obo/BFO_0000148)) | 'time treatment started'

</div>

However, "lethal insecticide time …" terms are labeled thusly for user-friendliness and to avoid needlessly complex labels.