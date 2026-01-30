**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

When building specifications within the application ontology GENEPIO, we work within a specific `information content entity` [[IAO:0000030](http://purl.obolibrary.org/obo/IAO_0000030)] branch for `data field` [[GENEPIO:0100586](http://purl.obolibrary.org/obo/GENEPIO_0100586)] classes.

---

# Designing Data Field Classes

Rules of thumb are:
* Use the `data field` branch.
* Make the field universal whenever possible, being only narrowing as needed.
  * It’s important to be specific in the creation of your concept to appropriately describe the concept at hand and avoid ambiguity with other, similarly labeled terms. However, the key to this rule is that you should make a concept no more specific than necessary for your application. The addition of extraneous information usually reduces interoperability with other data fields, making a concept too narrow to include things that would’ve otherwise been comparable.
* Use the `is about` [[IAO:0000136](http://purl.obolibrary.org/obo/IAO_0000136)] relation to describe the core concept(s) of your field is describing.

# Applying "is about"

`is about` [[IAO:0000136](http://purl.obolibrary.org/obo/IAO_0000136)] is an important annotation for this branch of classes as it helps us connect/associate or field specific classes with datasets that have decided to describe their classes using the pure concepts.  It also allows us to better manage composite concepts, as we need single identifier when applying the specification within a database or software tool. Composite concepts are sometimes necessary to appropriately address the needs of stakeholders because domain ontologies may wish to avoid making a precomposed term to avoid concept/term explosion within their ontology.

This way we also maintain relationship(s) to dataset descriptions that describe their data fields using non-data field classes. E.g. “date field” [[GENEPIO:0100632](http://purl.obolibrary.org/obo/GENEPIO_0100632)] is about “Date” [[NCIT:C25164](http://purl.obolibrary.org/obo/NCIT_C25164)]. When trying to apply the specification to a dataset already describing a field as “Date” [[NCIT:C25164](http://purl.obolibrary.org/obo/NCIT_C25164)] we can still see the association and interoperability.

# Why can't I just use the concept ID directly?

We chose the approach of having all fields as information content entities so that we:
- Can better provided other specification information
- Can clearly show when multiple concepts are being described by a single field (usually a consequence of meeting data collection and user needs)
- Can provide an intuitive polyhierarchy that allows use to relate different specification fields and their mappings to one another
- Can enable cross mapping with other data standards and specifications ([SSSOM](https://mapping-commons.github.io/sssom/mapping-predicates/) matching: exact, narrow, broad, related, close)
- and to handle the creation of picklist/permissible values that don't all nicely fit within a single domain ontology branch.

# Data Field Polyhierarchy

Theoretical example:

| field | database | is about |
| --- | --- | --- |
| environmental site field | maps to DATABASE X	| is about “env. site” [ID] |
| sewage site field | maps to DATABASE Y | is about “sewage” [ID] or "sewage site" [ID] |
| farm site field | maps to DATABASE Z | is about “farm” [ID] or "farm site" [ID] |

When trying to develop a specification that can receive data from DATABASE X/Y/Z, we know we can do this if we use the “environmental site field”, but if we’re working on a more specific DATABASE Z template, it would be sufficient to go with “farm site field”. Additionally, if we are working on making the specification compatible with a collection of datasets that specified one of their fields as “farm” ID, we can quickly see where the match occurs and more readily assess if they are comparable fields / data items.

# Reusing a Data Field within a Specification Template

So in most cases we would recommend structuring a template with one “<specific> data field” column and then relisting the sample multiple times for additional data points instead of creating additional instances (of which the amount needed can be difficult to predict).

Example, like this:

| sample ID | gene name | diagnostic assay |
| --- | --- | --- |
| sample#123 | E gene (orf4) | PCR |
| sample#123 | Spike gene (orf2) | PCR |
| sample#123 | orfa (pp1a) | PCR |

Instead of this:

| sample ID | gene name 1 | diagnostic assay 1 | gene name 2 | diagnostic assay 2 | gene name 3 |
| -- | -- | -- | -- | -- | -- |
| sample#123 | E gene (orf4) | PCR | Spike gene (orf2) | PCR | orfa (pp1a) |

If it is necessary to use the format above (usually due to user demands), and unique IDs are required for dynamic field referencing, then we need to use instance identifiers for all subsequent repeats of a column. **If unique IDs aren’t needed for the application of the specification, then the primary ID will be reused for each instance within the specification.** We do this clearly indicate the that these fields are describing the same concept and indeed interoperable, as this may not be obvious to non-ontologists unfamiliar with classes vs instances, which is also not obvious at glance at an ID.
