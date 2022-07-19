This page describes naming conventions to consistently label and define terms that follow a pattern and, rather than being added to the ontology through a ROBOT template, are added directly to the eupath_dev.owl file.

### Sites:
Terms that specify where some process occurs are classified under BFO:site and are labeled beginning with "location of …".

### Information:
Terms that have 'information content entity' as the immediate parent have labels that begin with "information on …" and then describe what the information represents. Boolean information terms are an exception.

### Boolean information:
Many project variables are Boolean information items that indicate whether some material entity was detected, some process was completed, etc. In the ontology they are clearly distinguished by "indicator…" at the beginning of the label and "An information content entity indicating…" at the beginning of the definition.

### Counts:
Terms describing how many instances of an entity are present are classified under STATO:count and are labeled beginning with "number of …".

### Time measurement data:
Some class labels begin with phrases used to identify common cases of time measurement data, as follows:

<div align="center">

beginning of label | type of time data represented
-- | --
duration of | duration of a process
date | calendar date
number of | frequency of processes over time (e.g. number of hours worked per week)
time of | point in time ([zero-dimensional temporal region](http://purl.obolibrary.org/obo/BFO_0000148))

</div>

However, "lethal insecticide time …" terms are labeled thusly for user-friendliness and to avoid needlessly complex labels.