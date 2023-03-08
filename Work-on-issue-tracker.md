When received a new issue tracker, 

1. Tag the issue with labels that indicate the type of the issue and the team related to the issue: 

**type of issue**
- [NTR](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/NTR)
- [Cleanup](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Cleanup)
- [Bug](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Bug)
- [Release](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Release)

**team that submitted the issue**
- [Team - ClinEpi](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Team%20-%20ClinEpi)
- [Team - Curation](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Team%20-%20Curation)
- [Team - ISA Genomics](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Team%20-%20ISA%20Genomics)
- [Team - MicrobiomeDB](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Team%20-%20MicrobiomeDB)
- [Team - PopBio](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/Team%20-%20PopBio)

2. Assign the assignee(s) (zhengj2007 and/or johnwjudkins) to work on the issue. 

3. The assignee(s) will work on the issue. The ontology team will discuss the issues when needed. 

**NTR issue** 
1. The assignee will first check whether the term is available in the external OBO ontology. If not, work on the term label, definition (textual and logical if applicable).
2. Then the assignee will request the term requester to review the mapped term or the label and definition. 
3. After approved by the term requester, the assignee will ask the ontology developer to review the issue.
4. After approved by both term requester and ontology developers:
 - If the term mapped to the external OBO ontology term, the assignee will import the term in the VEuPathDB ontology and create pull request
 - If not, but the term is not VEuPathDB specific, we may consider to submit the term to the appropriate external OBO ontology.
 - Otherwise, add the term in the VEuPathDB ontology and create pull request.
For adding new term in the VEuPathDB ontology, following annotations should be provided if available:
    - label
    - definition
    - definition source 
    - term editor/dc:contributor (both person name and ORCID if available)
    - term tracker item
    - ontology term requester

**Non-NTR issues**
1. The assignee will first comment on the issue including but not limited to propose the solution. Then let the issue submitter or other ontology developer review the issue.
2. If the issue need to be resolved by editing the ontology, the pull request will be made only after reach agreement on proposed changes.

Here are the labels used to indicate the issue progress status. 

**progress status**
- [status - in process](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/status%20-%20in%20process): 
Assignee is working on the issue
- [status - request submitter review](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/status%20-%20request%20submitter%20review): 
Request the issue submitter to review the issue
- [status - request review JJ](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/status%20-%20request%20review%20JJ): 
Request JJ to review the issue
- [status - request review JZ](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/status%20-%20request%20review%20JZ): 
Request JZ to review the issue
- [status - ready for pull request](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/status%20-%20ready%20for%20pull%20request): 
The issue has gone through discussion and review, ready to update the ontology
- [status - ready for OBO submission](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/status%20-%20ready%20for%20OBO%20submission): 
Term is ready to submit to external OBO Foundry ontology
- [status - wait for OBO response](https://github.com/VEuPathDB-ontology/VEuPathDB-ontology/labels/status%20-%20wait%20for%20OBO%20response): 
The issue related to the external OBO ontology and wait the response for further discussion

If we need to edit the ontology for issues, we must create pull request. The pull request will be created only after the changes have been approved via discussion on the issues. The pull request need to be reviewed by at least one ontology developer before merge. After the pull request approved and merged to the master, the branch will be deleted and the issue need to be closed. 