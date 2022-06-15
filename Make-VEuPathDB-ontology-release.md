1. **Make VEuPathDB ontology release file** 

* git clone VEuPathDB-ontology repository

* Run "Makefile" in the VEuPathDB-ontology repository by command `make`, it will generate the release file, eupath.owl, in the same directory as "Makefile".

2. **Review eupath.owl**

* review eupath.owl and fix issues in the development version if there are any. Rerun Makefile if any changes made in the development version.

3. **Go through Github release process**
  * Click 'release' at top menu bar at VEuPathDB-ontology/VEuPathDB-ontology page (https://github.com/VEuPathDB-ontology/VEuPathDB-ontology) or go to page: https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/releases
  * Click 'draft a new release' button on the release page
  * Fill the release associated information in the form 
       * Provide the release date in the format yyyy-mm-dd as tag version
       * Provide release title
       * Provide release notes (can be edited later)
  * Check "This is a pre-release" when we consider it is a release candidate for review. Then click "Publish release"
  * When we decide to make the official release, go to the release page and uncheck "This is a pre-release". Then click "Publish release"

4. **Add new release PURL**
  * Go to VEuPathDB ontology purl configuration file on oboFoundry purl repository:
https://github.com/OBOFoundry/purl.obolibrary.org/blob/master/config/eupath.yml
  * Click the edit button to make the following two changes:
  * Point eupath.owl to location of the latest release file under "products:" section
  * Add the new version IRI to the latest release file under "entries:" section
  * Create a pull request after making the changes and wait for automatic validation and administrator approval of the changes

5. **The latest release should be uploaded automatically to ontoBee, OLS and Bioportal**
  * The ontobee server will load the new ontology version over the weekend
  * Bioportal will index the new ontology version. Generally, it will take about 1 week to make a new ontology version ready to show on the site. 
  * We need to check whether the new release uploaded correctly 
