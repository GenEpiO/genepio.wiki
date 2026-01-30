**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

"Minting" refers to the process of actually making and releasing a new term, while "Reservation" refers to reserving an ID for a term that is still in-progress. For a time, we were using these terms interchangeably, so we refer to this as the "Mint / Reservation Protocol" but really there are two different processes at hand and what we are discussing are protocols regarding "ID Reservations".

# ID Reservation Protocol

## ID Ranges

ID ranges are managed in "genepio-idranges.owl". Curators are assigned their own range to work with when editing manually (i.e. within Protégé). These ranges are less convenient when using ROBOT tables as then you have to make sure to update your Protégé range so that you don't accidently reuse identifiers (because Protégé won't know they are otherwise used). To avoid this scenario, we have a "RESERVED FOR MINTS" range (described in the [`GENEPIO_TERM ID Reservations > README`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit#gid=198013327&range=A6) tab) that is dedicated to term ID reservations for automation purposes, or in some cases quick reservation times to meet a project deadline. If you are wanting your own range, create a new ID range for yourself with genepio-idranges.owl with a subset of the "unassigned" range (e.g. 100000 values); don't forget to also add these changes to the "ID ranges" table on this worksheet. We recommend you double check with the CIDGOH GenEpiO team before proceeding.				

## Protocol

1) Go to the current `<Year>` tab in the [`GENEPIO_Term ID Reservations`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit?usp=sharing) gSheet workbook.
> _If there isn't a tab yet for the current year, make a new one using the same headers as in the previous. Then copy over and/or generate at least 20 unused IDs that continue the unused ID range. You will also want to lock the previous years tab to warn people against editing it._
2) Fill in a row with an open ID (i.e., no cells in the row have been occupied other than the ID).
3) Fill in the required and (ideally) optional columns for your row, (see the [`LEGEND`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit#gid=1147804714&range=A1) tab for information on how to do this).
  * 
4) When curating your reserved ID(s), try to include the `reservation date` as an `editor note` annotation conveying `Drafted <YYYY-MM-DD>` as this information can be valuable for future reference.
5) Ideally, prepare a curation table for your terms sooner rather than later and be clear whose responsibility it is to curate them; by default the individual who created them are expected to curate them.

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

## Planned Obsolescence?

Refer to the GenEpiO Wiki: [Protocol: Planned Obsolescence](https://github.com/GenEpiO/genepio/wiki/Protocol:-Planned-Obsolescence).