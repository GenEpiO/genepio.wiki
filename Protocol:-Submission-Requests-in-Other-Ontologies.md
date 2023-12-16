**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

As an application ontology, GenEpiO's domain is smaller than many ontologies and often requires terms that overlap other domain ontologies in order to meet application needs. As a result of this, requests in other ontologies are a frequent endeavor and the CIDGOH team has developed processes for how to approach new / change term submission requests in other ontologies.

## Rule-of-Thumb

**Adjust your curation process to meet the expectations/guidance of the ontology you are targeting your submissions to. If no guidance is provided you can then use the default CIDGOH approach, but understand that they may not want to use all the annotations you request and whether this impacts the ontology you request your terms in.**

## Tracker Tabs

| Tab | About |
| --- | --- |
| `README` | Required reading before proceeding with using this document. |
| `LEGEND` | Legend of annotation headers and ROBOT commands, providing descriptions and guidance. |
| `draft` | Terms that are being "drafted" for submission. They are still being curated/discussed within the CIDGOH ontology team. Formatted in the preferred ROBOT template of the target ontology OR the default CIDGOH ROBOT template. |
| `submitted` | Submissions, usually via GitHub issues or pull requests, that are in process. This tab is for information relevant to CIDGOH about the request, not the actual list of submitted terms. To make it less confusing for the target ontology, batches of requests should have their own tab in the workbook. |
| `published` | A list of all terms, in their final published form, accepted by the target ontology. |
| `<submission>` | Individual submission ROBOT tables for batch requests. |


## Step 1) Find the Appropriate CIDGOH Submission Tracker

You can find a template and existing trackers in [`gDrive / ... / CIDGOH Ontology Documents / Submission Requests`](https://drive.google.com/drive/folders/1V4LOyqnuPkC1VYO2ERJB2apk0sOFv6AF?usp=sharing). If you don't have access to this folder please ask for assistance in CIDGOH SLACK `#onto_curation` or `#oc-or`.

![image](https://github.com/GenEpiO/genepio/assets/48695054/e97b0dd6-d538-48eb-9e18-f653d786f631)

**If a tracker already exists for the ontology** you are requesting in, proceed to that workbook and review the `README` and `LEGEND` tabs before proceeding.

![submission-requests_readme-legend drawio](https://github.com/GenEpiO/genepio/assets/48695054/88e0d0e5-653d-4952-8a5a-785a9e4445bd)

**If a tracker does NOT already exist for the ontology** you are requesting in, make a copy of the [`CIDGOH_<TEMPLATE> Submissions`](https://docs.google.com/spreadsheets/d/1eFYgjezDQdIqIO7qH6kYjAgHnY-f39GBHbmgtO3irco/copy) and rename it for the target ontology, saving it in the same folder as the other trackers.
- Make sure to update all the "cyan" shaded cells with information/guidance specific to the target ontology.
- If the target ontology has a ROBOT submission template, update the non-CIDGOH columns for the `draft` and `published` tabs to reflect this template. Also update the `LEGEND` tab to appropriately describe the template annotations and how to use them. Prioritize using guidance from the target ontology, but as backup you can pull information/guidance about these annotations from [`CIDGOH_Ontology Curation Templates > LEGEND`](https://docs.google.com/spreadsheets/d/1D5ARqwrH116pS-Z9v9UQHhcVct_iz3W0i2DV8hcRUQo/edit#gid=1546950012&range=A1), a comprehensive list of annotations and ROBOT commands used across CIDGOH. Example: [`CIDGOH_ENVO Submissions`](https://docs.google.com/spreadsheets/d/1bL3cHpHHuk3RrO7QFiL5poi82RKElMJFz_gczIqR-5A/edit?usp=drive_link)
  - If the target ontology has multiple templates, make a `draft` tab for all the templates applicable to your request. You don't need to address other templates at this time, but make sure they are mentioned in the `README` tab. For the `published` tab only include the common columns (hopefully they are all at the beginning of the template and in the same order). Example: [`CIDGOH_OBI Submissions`](https://docs.google.com/spreadsheets/d/1SiVgFDy9jOoFIhywvLjYLMBLqJsZ0B9An9170RYpQRM/edit?usp=drive_link).


## Step 2) Draft Your Request

![submission-request_draft drawio](https://github.com/GenEpiO/genepio/assets/48695054/9809484b-0b48-4776-b7d7-64880403492f)

Review the `README > draft tab Guidance`.

Go to the `draft` tab and add your new or change term requests. If you see a group of terms with the same parent as a term you are requesting, we recommend you group your term with those terms so that they can go into the same request together, making it easier for the target ontology to curate.

See the `LEGEND` tab for information on and about how to use the different columns (CIDGOH and non-CIDGOH columns). Don't add additional annotations, if you have specific annotations you need that the target ontology is agreement with you adding, you can add them at the `submitted`/`<submission>` stage.

Ask for feedback/review from curators related to the work for your term requests to make sure they are still meeting their intended need (e.g. can discuss in an Oc/Or Meeting). Proceed to Step 3 when everyone is in agreement with proceeding.

## Step 3) Submit Your Request

![submission-request_submitted drawio](https://github.com/GenEpiO/genepio/assets/48695054/a6b90a9a-360a-431d-bd3c-73c4f43b676b)

Review the `README > submitted tab Guidance`.

Provide all the information you can in a new row for your submission.

Review the `README > <submission> tab Guidance`.

Create a new `<submission>` tab with a copy of the columns from the `draft` tab. Add in the rows (we recommend no more than 10) for your submission, and then proceed to make your submission request - relabeling the tab with the corresponding GitHub request info (I = Issue, PR = Pull Request, # = Number; e.g. Issue Request #1467 can be labelled as `I#1467`).

Fill add in any remaining information to your submission row in the `submitted` tab and then delete the terms from the `draft` tab. We don't want to leave submitted terms in draft to avoid them ending up in multiple submissions.

## Step 4) Respond to Feedback

Occasionally follow-up on your submission request to respond to target ontology curator feedback/questions. Make sure to touch base with relevant contributors (recorded in the `submitted` tab) to make sure the requested changes don't stray away from the intended use / need of the original requests.

## Step 5) Once Your Request is Published

### 5.1) Fill in the `published` tab

![submission-request_published drawio](https://github.com/GenEpiO/genepio/assets/48695054/c24a5ea7-270b-49c1-85a2-70a813e69489)

Copy over your submission info to the `published` tab, making sure to align to the columns such that you skip copying into the new `Reported` column (Note: if your tracker has multiple `draft` templates you will only want to take values for the columns that are present in the `published` tab). Indicated the `Reported` column values as "FALSE" for new terms or "UPDATED" for changed terms.

Append "published" to your `<submission>` tab (e.g. `I#1467 (published)`) and then hide it.

Go to the submission row in the `submitted` tab and change the status to `Published`.

Double check the information in the `published` tab against the final release, updating it to reflect the changes the target ontology made.

### 5.2) Import the published terms

Import the published terms, or at least make a issue request to import said terms, into the intended recipient CIDGOH ontology (recorded in the `submitted` tab) and update any relevant resources (e.g. if for a specification the appropriate reference guides and templates).  

### 5.3) Report

Go review the `README` tab and go to the current year tab for [`CIDGOH_Ontology Reporting`](https://docs.google.com/spreadsheets/d/1hKupgYUUrDchpbe8nJpNQ6rY0nvZOVsZrI8Wd3evbrc/edit?usp=sharing).

Add a new row, being sure to address the term request counts as both `New Terms in other ontologies` and `New imported terms`. If any of the terms were to deprecate existing terms, instead add the count to `rehomed terms`.

Once complete, go back to the submission tracker `published` tab and update the `Reported` status column to "TRUE".

### 5.4) Deprecate GenEpiO Terms

_**IF APPLICABLE**_

If there are GenEpiO IDs in the `CIDGOH IDs` column, that is an indicator that the publication of these term(s) are intended to replace existing term(s) in GenEpiO.

- **Scenario 1) Deprecating an existing term in GENEPIO that wasn't originally intended to be deprecated**, in which case proceed with the standard [Obsolescence and Deprecation Protocol](https://github.com/GenEpiO/genepio/wiki/Protocol:-Obsolescence-and-Deprecation-(to%E2%80%90do)).

- **Scenario 2) Deprecating temporary GenEpiO IDs that were minted as placeholders while awaiting the release of the terms in the target ontology**, in which case proceed with [Planned Obsolescence Protocol](https://github.com/GenEpiO/genepio/wiki/Protocol:-Planned-Obsolescence).
