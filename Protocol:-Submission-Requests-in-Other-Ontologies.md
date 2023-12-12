As an application ontology, GenEpiO's domain is smaller than many ontologies and often requires terms that overlap other domain ontologies in order to meet application needs. As a result of this, requests in other ontologies are a frequent endeavor and the CIDGOH team has developed processes for how to approach new / change term submission requests in other ontologies.

## Rule-of-Thumb

**Adjust your curation process to meet the expectations/guidance of the ontology you are targeting your submissions to. If no guidance is provided you can then use the default CIDGOH approach, but understand that they may not want to use all the annotations you request and whether this impacts the ontology you request your terms in.**

## Tracker Tabs & Workflow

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

**If a tracker already exist for the ontology** you are requesting in, proceed to that workbook and review the `README` and `LEGEND` tabs before proceeding.

**If a tracker does NOT already exist for the ontology** you are requesting in, make a copy of the [`CIDGOH_<TEMPLATE> Submissions`](https://docs.google.com/spreadsheets/d/1eFYgjezDQdIqIO7qH6kYjAgHnY-f39GBHbmgtO3irco/copy) and rename it for the target ontology, saving it in the same folder as the other trackers.
- Make sure to update all the "cyan" shaded cells with information/guidance specific to the target ontology.
- If the target ontology has a ROBOT submission template, update the non-CIDGOH columns for the `draft` and `published` tabs to reflect this template. Also update the `LEGEND` tab to appropriately describe the template annotations and how to use them. Prioritize using guidance from the target ontology, but as backup you can pull information/guidance about these annotations from [`CIDGOH_Ontology Curation Templates > Annotation LEGEND`](https://docs.google.com/spreadsheets/d/1D5ARqwrH116pS-Z9v9UQHhcVct_iz3W0i2DV8hcRUQo/edit#gid=1546950012&range=A1). Example: [`CIDGOH_ENVO Submissions`](https://docs.google.com/spreadsheets/d/1bL3cHpHHuk3RrO7QFiL5poi82RKElMJFz_gczIqR-5A/edit?usp=drive_link)
  - If the target ontology has multiple templates, make a `draft` tab for all the templates applicable to your request. You don't need to address other templates at this time, but make sure they are mentioned in the `README` tab. For the `published` tab only include the common columns (hopefully they are all at the beginning of the template and in the same order). Example: [`CIDGOH_OBI Submissions`](https://docs.google.com/spreadsheets/d/1SiVgFDy9jOoFIhywvLjYLMBLqJsZ0B9An9170RYpQRM/edit?usp=drive_link).


## Step 2) Draft Your Terms




## Reporting