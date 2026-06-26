**The GENEPIO Mints Tracker** was built to support GENEPIO curators in their quest to make sure every mint is accounted for and merged into [genepio.owl](https://github.com/GenEpiO/genepio/blob/master/genepio.owl).

**What it does:** The GENEPIO Mints Tracker determines where each of the GENEPIO mints stands in terms of the curation workflow, and finds out where each mint can be found in GENEPIO's Google Sheets ecosystem. It stores its findings in the [Mints Review sheet](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit?gid=1337774973#gid=1337774973) (screenshot below). 

<img width="1761" height="600" alt="image" src="https://github.com/user-attachments/assets/2697477d-1cda-4406-be43-0fd8480266f0" />


**More specifically:** The Mints Tracker is a Python script that uses the [Google Sheets API](https://github.com/googleapis/google-api-python-client/tree/main/docs). It searches for each of the mints in [genepio.owl](https://github.com/GenEpiO/genepio/blob/master/genepio.owl), the GENEPIO Robot tables, and GENEPIO curation sheets, and generates a report of where each mint is found and what kind of match was discovered there (``id_match``, ``label_match``, ``id_and_label_match``, or ``no_match``). From there, it automatically updates the "merged" column for each of the mints sheets. The Mints Tracker also takes note of duplicated labels in the mints sheets and counts how many mints are found or not for each subset.

**How to use the Mints Tracker:** The full documentation, scripts and instructions can all be found at https://github.com/miseminger/GoogleSheetsSpellbook. 

**Can the Tracker be used for other ontologies too?** Yes! The Tracker can be used for any ontology so long as the mints sheets, OWL file, ROBOT tables and curation sheets meet a few formatting requirements. See the [repository](https://github.com/miseminger/GoogleSheetsSpellbook) for more information on how to adapt the Tracker to your use case.

**Authorship:** The Mints Tracker was created by Madeline Iseminger ([@miseminger](https://github.com/miseminger)) in 2026, with suggestions and feedback from Rhiannon Cameron ([@cmrn-rhi](https://github.com/cmrn-rhi)), Charlie Barclay ([@cbarcl01](https://github.com/cbarcl01)), and Emma Griffiths ([@griffie](https://github.com/griffie)).