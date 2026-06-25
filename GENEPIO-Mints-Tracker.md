The GENEPIO Mints Tracker is a Python script that automatically generates the [Mints Review sheet](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit?gid=1337774973#gid=1337774973). The Tracker searches for each of the mints in genepio.owl, the GENEPIO Robot tables, and GENEPIO curation sheets, and generates a report of where each mint is found and what kind of match was discovered there (``id_match``, ``label_match``, ``id_and_label_match``, or ``no_match``). From there, it automatically updates the "merged" column for each of the mints sheets. 

<img width="1756" height="465" alt="image" src="https://github.com/user-attachments/assets/609b52cb-1cf2-46ce-8e7a-69a44ddf716b" />

The Mints Tracker also takes note of duplicated labels in the mints sheets and counts how many mints are found or not for each subset.

The full documentation, scripts and instructions can all be found at https://github.com/miseminger/GoogleSheetsSpellbook. 
The Mints Tracker was developed by Madeline Iseminger in 2026.