* [make imports](Make-commands#make-imports)
* [make modules](Make-commands#make-modules)
* [make test](Make-commands#make-test)
* [make](Make-commands#make)
* [make clean](Make-commands#make-clean)

### <a id="make-imports">make imports</a>
-- **Update import OWL files using OntoFox**

1. Update the local git repository

2. Update the Ontofox input files that is under /src/ontology/OntoFox-input 

3. Run `make imports`, it will generate the OWL file if any OntoFox-input file(s) updated using OntoFox and make the base file to reduce inconsistency 
<br>Note: Generally it will automatically identify which OntoFox input file has been changed and only update that import OWL file

4. Run `make -B imports`, it will force to generate all import OWL files based on the OntoFox input files no matter they have been changed or not. 

5. The import_UO_instance.owl cannot be regenerated using make imports, since the UO defined some terms as both classes and instances. Some edits need to be made manually as follow:
* replace 'owl:Class' by 'owl:NamedIndividual' of imported terms (not their parent classes)
* replace 'rdfs:subClassOf' by 'rdf:type'
<br>Note: The OWL file will look weird after replacement, better open in the Protege and save it for making nice format OWL file.

6. Run `git diff` to check new generated OWL files under /src/ontology/imports/ to make sure the changes are correct before commit to the github repository

### make modules
-- **Update module OWL files using ROBOT templates**

1. Update the local git repository

2. Update the template files that is under /src/ontology/templates

3. Run `make modules`, it will generate the OWL file if any template file(s) updated using ROBOT template
<br>Note: Generally it will automatically identify which template file has been modified and only update that module OWL file

4. Run `make -B modules`, it will force to regenerate all module OWL files based on the template files no matter they have been changed or not. 

### make test
-- **Check issues**

1. Update the local git repository

2. Run `make test`. It will verify that no invalid EUPATH IRI, no missing label or multiple labels, no multiple textual definitions for any VEuPathDB ontology terms. And it will run Hermit reasoner to validate the consistency.

### make
-- **Update import and modules, check issues, and make release**

1. Update the local git repository

2. Run `make`
- Update import OWL file(s) if any OntoFox input file changed
- Update module OWL file(s) if any template file changed
- Check any issues in the VEuPathDB ontology
- Make VEuPathDB ontology release file
- Report any OBO Foundry principle violations, the report is saved in the file, ROBOT_report.tsv

### make clean
-- **Remove generated temporary files during make**

Run `make clean`  



