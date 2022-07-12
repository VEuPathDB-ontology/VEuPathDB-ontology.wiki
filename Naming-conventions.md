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
Time measurement data terms may be defined differently depending on whether they measure the duration of a process or mark a point or range of time (such as the time on a clock or date on a calendar, respectively) at which the process occurs. In the first case, the label begins with "duration of …". Calendar date labels begin with "date of …", and time points begin with "time of …". However, "lethal insecticide time …" terms are labeled thusly for user-friendliness and to avoid needlessly complex labels.  Finally, terms about the frequency of a process over time, such as the number of hours a week one works, are labeled beginning with "number of …" 