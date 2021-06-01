1. Update the local git repository
2. Update the Ontofox input files that is under /src/ontology/OntoFox-input 
3. Run `make imports`, it will generate the OWL file if any OntoFox-input file(s) updated using OntoFox and make the base file to reduce inconsistency
4. Run `make -B imports`, it will regenerate all OWL files based on the OntoFox input files under /src/ontology/OntoFox-input except input_UO_instance.txt since the UO defined some terms as both classes and instances.
5. Run `git diff` to check new generated OWL files under /src/ontology/OntoFox-input/OntoFox_outputs/ to make sure the changes are correct before commit to the github repository