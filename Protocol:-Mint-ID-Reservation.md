**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

"Minting" refers to the process of actually making and releasing a new term, while "Reservation" refers to reserving an ID for a term that is still in-progress. For a time, we were using these terms interchangeably, so we refer to this as the "Mint / Reservation Protocol" but really there are two different processes at hand and what we are discussing are protocols regarding "ID Reservations".

# ID Reservation Protocol

ID ranges are managed in "genepio-idranges.owl". Curators are assigned their own range to work with when editing manually (i.e. within Protégé). These ranges are less convenient when using ROBOT tables as then you have to make sure to update your Protégé range so that you don't accidently reuse identifiers (because Protégé won't know they are otherwise used). To avoid this scenario, we have a "RESERVED FOR MINTS" range (described in the [`GENEPIO_TERM ID Reservations > README`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit#gid=198013327&range=A6) tab) that is dedicated to term ID reservations for automation purposes, or in some cases quick reservation times to meet a project deadline. If you are wanting your own range, create a new ID range for yourself with genepio-idranges.owl with a subset of the "unassigned" range (e.g. 100000 values); don't forget to also add these changes to the "ID ranges" table on this worksheet. Recommend you double check with the CIDGOH GenEpiO team before proceeding.				

## Protocol

1) Go to the current `<Year>` tab in the [`GENEPIO_Term ID Reservations`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit?usp=sharing) gSheet workbook.
2) Fill in a row with an open ID (i.e. now other cells in the row have been occupied).
3) Fill in the required and (ideally) the other columns for your row, (see the [`LEGEND`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit#gid=1147804714&range=A1) tab for information on how to do this).
4) When curating your reserved ID(s), don't forget to include the `reservation date` as an `editor note` annotation conveying `Drafted <YYYY-MM-DD>` as this information can be valuable for future reference.
5) Ideally, prepare a curation table for your terms sooner rather than later.

**Note:** If you're only reserving the ID for a temporary GENEPIO term, that is expected to be rehomed in another ontology, follow the [Planned Obsolescence Protocol](Planned Obsolescence Protocol) below.

## What to do if there are no more IDs in the `<Year>` tab?

That's not a problem, just go to the end of the `IRI` column and select several sequential cells.

![IRI sequential cell selection](https://github.com/GenEpiO/genepio/assets/48695054/e68067f7-e34c-4e02-bb41-993dcef1ebd8)

Select and hold the blue dot that appears in the bottom right corner of your selection, then drag down the column for several rows and new IDs will be generated in sequence. Add as many as you need, provided you don't go beyond the limit of the "RESERVED FOR MINTS" range (<=GENEPIO:299999). If you reach this limit consult a GenEpiO lead on adding a new range.

![IRI sequential cell selection drag down](https://github.com/GenEpiO/genepio/assets/48695054/d4f9496d-91c1-428f-822f-40b23397251e)

![IRI sequential cell new rows of values added to sequence](https://github.com/GenEpiO/genepio/assets/48695054/f5b986a6-3036-4fe3-a000-b0654d16ff2b)


## What if I don't end up needing the ID I reserved?

Provided the ID has not been published anywhere at the time, you can do the following:

- ~~Strikethrough~~ the `ontology ID`.
- Change the `subset` dropdown to "CANCELLED".
- Leave a `comment / editor note` about why this ID is no longer reserved.
- Change `merged` to "N/A" so it is no longer considered for ID merge checks.
- You are welcome to leave the other information that was already present for the reservation.
- Don't worry about the ID going to waste, there are so many IDs available this isn't a significant loss. If we are in desperate need in the future we can run a check for unused IDs and make use of them, but there's no need to both to do so at this time.

If the _**ID has already been published somewhere and thus gone into use**_ you MUST still merge the ID into GenEpiO and then complete the [Obsolescence and Deprecation Protocol](https://github.com/GenEpiO/genepio/wiki/Protocol:-Obsolescence-and-Deprecation-(to%E2%80%90do)).

## Checking ID Statuses (In-Progress)

It's important to make sure that the IDs that have been reserved (and possibly gone out for use in a specification or other application) are ACTUALLY curated and attended to.

## Archiving

When one is certain that all the reserved IDs within a tab has been addressed (`merged` = TRUE for all non-cancelled IDs), append "(archive)" to the tab label. Optionally "hide" the tab if the workbook is appearing overly cluttered. **Example:** [`2021 (archive)`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit#gid=0&range=A1)

# Planned Obsolescence Protocol

**AKA Temporary Mints / ID Reservations Protocol**

GENEPIO is an application ontology, and consequently curators often have to request new terms in other domain ontologies which then get imported to address application needs. This can add on a lot of time for a term request, because not only do GENEPIO curators need to take the time to curate the terms to determine an appropriate home, they also have to request said term, wait for curation/review, and wait for the eventual publication in the target ontology. This can take days, months, or in many cases years due to a lack of resources and personnel to manage the curator workload at said ontologies.

## Rule-of-Thumb

**Don't mint / reserve GENEPIO IDs for terms being requested in other ontologies unless absolutely necessary.**

## When is it necessary?

**SCENARIO 1)** Sometimes, to meet publication deadlines (e.g. of a data specification) we need an identifier that people can look-up and find a term (which is the promise we sold them in the benefit of using ontologies), which is a problem for terms taking years to get incorporated into a domain ontology. In this case we reserve and use GENEPIO IDs in the specification because (a) it is the only identifier we have at the time, (b) the target ontology may not accept the term and we need to request elsewhere, and (c) it may still end up as a non-temporary GENEPIO term if another home cannot be found for it at this time (i.e. there isn't yet an appropriate domain ontology to house it).

**SCENARIO 2)** In some cases IDs are assigned by the target ontology, published within the specification, but while still "in-progress" limbo of a target ontology when it comes to publication. In this scenario, those target ontology IDs have already been released in the form of a template or other application and so datasets are already associated with them. We don't want to confuse the situation, especially if there is no convenient means of normalization to a new identifier.

- In this scenario we can still mint new temporary GENEPIO terms, but we will not replace the IDs in the specification applications, instead we'll include them in the GENEPIO version as an `alternative label` annotation. We use `alternative label` because this will result in search "hits" on ontology look-up services like [OLS](https://www.ebi.ac.uk/ols4/) and [Ontobee](https://ontobee.org/).
- Also, all other annotations will ideally be exactly as requested in the target ontology submission, even if it isn't exactly how we normally ontologize GENEPIO terms as the temporary GENEPIO version should be in alignment with the target ontologies submission preferences.

## Protocol

Ideally, you have already begun drafting term requests for the target ontologies where you're hoping these terms will reside. If not, you may need to revisit this protocol part-way through once you have begin that process.

1) Go to the current `<Year>` tab in the [`GENEPIO_Term ID Reservations`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit?usp=sharing) gSheet workbook.
2) Fill in a row with an open ID (i.e. no other cells in the row have been occupied).
3) Fill in the required and other relevant columns (see the [`LEGEND`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit#gid=1147804714&range=A1) tab for information on how to do this).
   - When known, in the `OTHER Submission Request (URL)` column include a link to the term submission request in the target ontology.
4) List your reference IDs in the appropriate rows of the [`Target Ontology Submissions Tracker`](https://drive.google.com/drive/folders/1V4LOyqnuPkC1VYO2ERJB2apk0sOFv6AF?usp=drive_link) - make sure these GENEPIO IDs remain associated with the requested terms as they move through the `draft`, `submission`, and `published` stages.
5) While awaiting publication, copy your term request information over to the appropriate tab of the ['GENEPIO_ROBOT Temporary Tables'](https://docs.google.com/spreadsheets/d/1YyOUUQdaLyvwqcEb1prTHTPru9jtW06QMdfUnm7K_wM/edit?usp=drive_link) workbook.
   - Be sure to review the README and LEGEND guidance on using this worksheet and only include information matching the columns present in the relevant tab(s).
   - In these tables, the active ID will the GENEPIO ID and the target ontology ID should be present as an `alternative label` - this to ensure if users search for the target ontology ID, before it has been released by said ontology they will at least find our initial draft version of the term.
   - Also make an `editor note` indicating something along the lines of ```Planned Obsolescence: this term is a placeholder for a term requested in another ontology. Once the appropriate ontology term is available, this term’s identifier will be obsoleted with a “term replaced by” ID of the other term.```
6) Update the associated Temporary Term Tables (more info below) in GENEPIO and either update the ontology using ODK and ROBOT or notify another GENEPIO curator so that they can do so for you.

**Submission Requests Published**

7) Now that the term requests are live in the target ontology, you can proceed with following the [Obsolescence and Deprecation Protocol](https://github.com/GenEpiO/genepio/wiki/Protocol:-Obsolescence-and-Deprecation-(to%E2%80%90do)) for terms within ROBOT tables.

**Note:** Don't forget to complete the appropriate [`Submission Tracker`](https://drive.google.com/drive/folders/1V4LOyqnuPkC1VYO2ERJB2apk0sOFv6AF?usp=drive_link) process by copying your `submitted` terms to the `published` tab.

### GENEPIO Temporary Term Tables (in-progress)
