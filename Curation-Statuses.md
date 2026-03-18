# UNDER DEVELOPMENT

Curation statuses used to monitor the development of ontology terms within GENEPIO; note that the "guidance" column is specific to GENEPIO and may not be transferable to the ontologies. Curation statuses use instances of the 

**Curation Status Specification** [[IAO:0000078](http://purl.obolibrary.org/obo/IAO_0000078)]: The curation status of the term. The allowed values come from an enumerated list of predefined terms. See the specification of these instances for more detailed definitions of each enumerated value.

| Curation Status Specification | CURIE | Definition | Guidance |
| --- | --- | --- | --- |
| uncurated | IAO:0000124 | Nothing done yet beyond assigning a unique class ID and proposing a preferred term. |  |
| metadata incomplete | IAO:0000123 | Class is being worked on; however, the metadata (including definition) are not complete or sufficiently clear to the branch editors. |  |
| metadata complete | IAO:0000120 | Class has all its metadata, but is either not guaranteed to be in its final location in the asserted IS_A hierarchy or refers to another class that is not complete. |  |
| pending final vetting | IAO:0000125 | All definitions, placement in the asserted IS_A hierarchy and required minimal metadata are complete. The class is awaiting a final review by someone other than the term editor. |  |
| requires discussion | IAO:0000428 | A term that is metadata complete, has been reviewed, and problems have been identified that require discussion before release. Such a term requires editor note(s) to identify the outstanding issues. |  |
| ready for release | IAO:0000122 | Class has undergone final review, is ready for use, and will be included in the next release. Any class lacking "ready_for_release" should be considered likely to change place in hierarchy, have its definition refined, or be obsoleted in the next release. Those classes deemed "ready_for_release" will also derived from a chain of ancestor classes that are also "ready_for_release." |  |
| example to be eventually removed | IAO:0000002 | _Not provided_ |  |
| organizational term | IAO:0000121 | Term created to ease viewing/sort terms for development purpose, and will not be included in a release |  |
| to be replaced with external ontology term | IAO:0000423 | Terms with this status should eventually replaced with a term from another ontology. | This should be applied to all temporarily minted GENEPIO entities. |