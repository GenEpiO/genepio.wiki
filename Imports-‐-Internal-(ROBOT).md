# Overview

Internal imports bring in GENEPIO terms. These terms are maintained using **ROBOT via the ODK** workflow and may be handled as static tables or merged directly into core ontology files, depending on their intended stability and governance. This protocol describes how to update internal static tables and how to merge temporary tables into the main ontology when appropriate.

## Import Table Types

**Internal Static Tables** are ROBOT‑generated OWL import modules that remain separate from the main `genepio-edit.owl` file.
- Source data are maintained as TSV files under the robot/ subdirectory
- Generated OWL files are stored alongside external import OWLs
- Used for internally governed terms that benefit from tabular maintenance, clear provenance, or limited coupling to the core ontology

**Internal temporary tables** use ROBOT for efficient term curation and review, but are intended for eventual merging into `genepio-edit.owl`.
- TSVs are curated using ROBOT workflows for speed and consistency
- Resulting OWL artifacts may be short‑lived
- Once stabilized, terms are merged into the main ontology and the temporary tables retired

## External vs Internal Imports

**External imports** are imports drawn from ontologies that are not GENEPIO. These are typically maintained as static import tables; i.e., they are managed as separate external files and are not merged into the main GENEPIO OWL files. This approach helps preserve clear boundaries between GENEPIO content and externally governed vocabularies. 

**Internal imports** originate from within the GENEPIO ecosystem. Depending on the nature and stability of the terms involved, these imports may either remain as static imports or be merged directly into the primary GENEPIO OWL files. The decision is based on what is most appropriate for long‑term maintenance, governance, and reuse of the terms in question.

## Relevant Files

```
src/
├── ontology/
│   ├── imports/
│   │   ├── robot/
│   │   │   ├── *_import.tsv      # ROBOT input tsv template - EDITABLE
│   │   ├── *_import.owl          # ROBOT Generated import OWL files for reference by edit.owl - DO NOT EDIT

imports/                  
├── *_import.owl                  # ODK Generated import OWL files for full.owl - DO NOT EDIT
```

# Protocol: Update Static Tables

[UNDER CONSTRUCTION]

<Put detailed protocol and guidance here>

## Quick Reference

[UNDER CONSTRUCTION]
<Super concise version see example under external imports>


# Protocol: Merging Temporary Tables

[UNDER CONSTRUCTION]
<Put detailed protocol and guidance here>

## Quick Reference

[UNDER CONSTRUCTION]
<Super concise version see example under external imports>