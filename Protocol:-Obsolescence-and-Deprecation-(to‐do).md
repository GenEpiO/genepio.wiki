**Authors:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)], Charlotte Barclay [[0000-0001-8008-8249](http://orcid.org/0000-0001-8008-8249)]

---

Term deprecation is an important part of the OBO Foundry principle "Documentation (principle 8)". It is a means of "retiring" obsolete terms in a manner that doesn't leave users who depend on the resource without an alternative. More on term deprecation/obsolescence in [GenEpiO Wiki: Specification Deprecation & Normalizing IDs](https://github.com/GenEpiO/genepio/wiki/Specification-Deprecation-&-Normalizing-IDs).

# Protocol

This can be done manually or using the CIDGOH [`ROBOT Obsolete`](https://docs.google.com/spreadsheets/d/1D5ARqwrH116pS-Z9v9UQHhcVct_iz3W0i2DV8hcRUQo/edit#gid=904688657&range=A1) template.

**IMPORTANT:** If you are deprecating term(s) that are within a ROBOT import file you will need to move your term to the GENEPIO [`deprecation`](https://docs.google.com/spreadsheets/d/1L1051tGcWerbCJkFPnBTe6gQ_9sYuthvmNPNf7Ljtq4/edit#gid=804226631&range=A1) ROBOT table. The deprecation will not take if you try to manually deprecate an import within Protégé. In the future the intention is to rehome all obsolete terms to this (or a similarly labelled) import file.

1. **Identify, create, or import the term that will render the term in question obsolete.**
   - _If creating a new term, make sure non-obsolete annotations are applied to the new version before proceeding to deprecate the obsolete version. Also make sure to move any associated subclasses over to the new term._
2. **Append `obsolete: ` as a prefix to the label annotation for the term being deprecated.**
3. **Remove all parent class, subclass, and other relations/axioms from the deprecated term.**
   - _The obsolete term should no appear at the top level of the ontology hierarchy when viewing from Protégé._
4. **Add the [`term replaced by`](http://purl.obolibrary.org/obo/IAO:0100001) annotation, directed to the term (from step 1) replacing this term.**
5. **Add the [`deprecated`](http://www.w3.org/2002/07/owl#deprecated) annotation with the `true` (data type value: `xsd:boolean`) or the ontology ID (data type value: `xsd:string`).**
   - _If using a gSheet ROBOT template input it as a lowercase "true" rather than the autoformatted "TRUE" as that can cause a ROBOT error._
6. **Add the [`has obsolescence reason`](http://purl.obolibrary.org/obo/IAO_0000231) annotation** as a clarifying comment or one of the allowed values dictated by the [`obsolescence reason specification`](http://purl.obolibrary.org/obo/IAO_0000225).
7. **Move data within `genepio-edit.ofn` to `deprecation.ofn`** (i.e., genepio-edit merged and not currently managed via a ROBOT template):
   - select all the metadata values
   - right-click and select `Move axiom(s) to ontology...`
   - select `deprecation.ofn`
   - save
<p align="center"><img width="250" height="109" alt="image" src="https://github.com/user-attachments/assets/7ef5f9b4-02ed-438a-ac0f-caecc9f624b5" /></p>





**NEXT STEPS**

8) **Report in the [`CIDGOH_Ontology Reporting`]**(https://docs.google.com/spreadsheets/d/1hKupgYUUrDchpbe8nJpNQ6rY0nvZOVsZrI8Wd3evbrc/edit#gid=640264869) tracker.
9) **Propagate changes out to any project resources that reference the deprecated label and/or ID**

# Annotations

| Annotation | ROBOT Command | Annotation Description | Curation Guidance | [ROBOT Command Info](https://robot.obolibrary.org/template)| Example |
| --- | --- | --- | --- | --- | --- |
| `term replaced by` | A 'term replaced by' | Use on obsolete terms, relating the term to another term that can be used as a substitute. [IAO:0100001] | For term deprecation. Only use terms that are currently in the ontology intended to receive these terms. | Single term replaced by "string annotation" (A). | GENEPIO:0100003 |
| `deprecated` | AT deprecated^^xsd:boolean | The annotation property that indicates that a given entity has been deprecated. | Indicate "true" if deprecated. Otherwise do not include the annotation. IMPORTANT: You may run into an error if your worksheet autoformats to their boolean of "TRUE", in which case make sure it instead has a plain text formatted "true". | Single deprecated annotation expecting a "typed annotation" (AT) as input. ^^ characters seperate out the annotation property from the datatype (in this case xsd:boolean). | true |
| `deprecated` | AT deprecated^^xsd:boolean | The annotation property that indicates that a given entity has been deprecated. | Indicate "true" if deprecated. Otherwise do not include the annotation. IMPORTANT: You may run into an error if your worksheet autoformats to their boolean of "TRUE", in which case make sure it instead has a plain text formatted "true". | Single deprecated annotation expecting a "typed annotation" (AT) as input. ^^ characters seperate out the annotation property from the datatype (in this case xsd:boolean). | true |
| `obsolescence reason` | A has obsolescence reason | The reason for which a term has been deprecated. | CIDGOH practice is that this field is not required if "term replaced by" has been utilized, and when it is used this field has often been treated as a comment (e.g. "rehomed in domain ontology"). However, in other cases or as a default approach it is good practice to use a one of the permissible values (listed under "instances") of "obsolescence reason specification" http://purl.obolibrary.org/obo/IAO_0000225. | Obsolescence reason "string annotation" (A). | [term imported](http://purl.obolibrary.org/obo/IAO_0000228) |