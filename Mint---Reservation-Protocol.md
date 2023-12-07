# Mint / Reservation Protocol

"Minting" refers to the process of actually making and releasing a new term, while "Reservation" refers to reserving an ID for a term that is still in-progress. For a time, we were using these terms interchangeably, so we refer to this as the "Mint / Reservation Protocol" but really there are two different processes at hand.

# ID Reservation Protocol

https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit?usp=sharing

# Temporary Mints / ID Reservations

**AKA Planned Obsolescence**

GENEPIO is an application ontology, and consequently curators often have to request new terms in other domain ontologies which then get imported to address application needs. This can add on a lot of time for a term request, because not only do GENEPIO curators need to take the time to curate the terms to determine an appropriate home, they also have to request said term, wait for curation/review, and wait for the eventual publication in the target ontology. This can take days, months, or in many cases years due to a lack of resources and personnel to manage the curator workload at said ontologies.

**RULE-OF-THUMB:** Don't mint / reserve GENEPIO IDs for terms being requested in other ontologies unless absolutely necessary.

**When is it necessary?**

Scenario 1) Sometimes, to meet publication deadlines (e.g. of a data specification) we need an identifier that people can look-up and find a term (which is the promise we sold them in the benefit of using ontologies), which is a problem for terms taking years to get incorporated into a domain ontology.

Scenario 2) In some cases IDs are assigned, published within the specification, but while still "in-progress" limbo of a target ontology when it comes to publication. In this scenario, those target ontology IDs have already been released in the form of a template or other application and so datasets are already associated with them. We don't want to confuse the situation, especially if there is no convenient means of normalization to a new identifier.

- In this scenario we can still mint new temporary GENEPIO terms, but we will not replace the IDs in the specification applications, instead we'll include them in the GENEPIO version as an `alternative label` annotation. We use `alternative label` because this will result in search "hits" on ontology look-up services like [OLS](https://www.ebi.ac.uk/ols4/) and [Ontobee](https://ontobee.org/).
- Also, all other annotations will ideally be exactly as requested in the target ontology submission, even if it isn't exactly how we normally ontologize GENEPIO terms as the temporary GENEPIO version should be in alignment with the target ontologies submission preferences.

## Planned Obsolescence Protocol



Planned Obsolescence: this term is a placeholder for a term requested in another ontology. Once the appropriate ontology term is available, this term’s identifier will be obsoleted with a “term replaced by” ID of the other term.



