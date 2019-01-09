1. **Make EuPathDB ontology release file** 

* git clone EuPath-ontology repository

* Run "Makefile" in the EuPath-ontology repository, it will generate the release file, eupath.owl, under the same directory of "Makefile".

2. **Review the eupath.owl**

* review eupath.owl and fix issues in the development version if there is any. Rerun Makefile if any changes made in the development version.

3. **Go through Github release process**
  * Click 'release' at top menu bar at EuPath-ontology/EuPath-ontology page (https://github.com/EuPath-ontology/EuPath-ontology) or go to page: https://github.com/EuPath-ontology/EuPath-ontology/releases
  * Click 'draft a new release' button on the release page
  * Fill the release associated information in the form 
       * Provide the release date in the format yyyy-mm-dd as tag version
       * Provide release title
       * Provide release notes (can be edited later)
  * Check "This is a pre-release" when we consider it is a release candidate for review
  * Click "Publish release"
  * When we decide to make the official release, go to the release page and uncheck "This is a pre-release".

4. **Add new release PURL**
  * Go to EuPathDB ontology purl configuration file on oboFoundry purl repository:
https://github.com/OBOFoundry/purl.obolibrary.org/blob/master/config/eupath.yml
  * Point eupath.owl to location of the latest release file under "products:" section
  * Add version IRI to the latest release file under "entries:" section
  * Create pull request after changes made and wait for automatic validation and administrator approve the changes

5. **The latest release will be uploaded automatically to the ontoBee and Bioportal**
  * The ontobee server loads new version of ontology every weekend
  * The bioportal will add index to the new ontology. Generally, it will take about 1 week for making a new ontology ready to show on the site. 