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
Legend:
- EDITABLE: Source files intended for manual curation
- DO NOT EDIT: Scripts or generated artifacts
```

```
src/
└── ontology/                     # Protocol workspace
    ├── run.sh                    # ODK docker wrapper (DO NOT EDIT)
    └── imports/
        ├── *_import.owl          # ROBOT-generated internal import OWLs (DO NOT EDIT)
        └── robot/
            └── *_import.tsv      # ROBOT input tables (EDITABLE)

imports/                  
└── *_import.owl                  # ODK-generated release import OWLs (DO NOT EDIT)
```

# Protocol: Update Tables

## Quick Reference

[UNDER CONSTRUCTION]
<Super concise version see example under external imports>

## Step-by-Step

[UNDER CONSTRUCTION]

<Put detailed protocol and guidance here>

`MacOS/Linux`

```
sh run.sh robot template --template imports/robot/test.tsv --input "genepio-full.owl" --ontology-iri "http://purl.obolibrary.org/obo/genepio/imports/test.owl" --output imports/test.owl
```




# Protocol: Merging Temporary Tables

## Quick Reference

[UNDER CONSTRUCTION]
<Super concise version see example under external imports>

## Step-by-Step

[UNDER CONSTRUCTION]
<Put detailed protocol and guidance here>

# Protocol: Removing Static Tables from Direct Imports

**UNDER CONSTRUCTION**

need to remove artifacts from catalogue file.

# Static Tables ROBOT Commands

ROBOT commands quick reference for copy-paste repeatedly reference static tables.

Deprecation Import
```
sh run.sh robot template --template imports/robot/deprecation_import.tsv --input "genepio-full.owl" --ontology-iri "http://purl.obolibrary.org/obo/genepio/imports/deprecation_import.owl" --output imports/deprecation_import.owl
```

spec_term (mint)
```
sh run.sh robot template --template imports/robot/specification_mint_import.tsv --input "genepio-full.owl" --ontology-iri "http://purl.obolibrary.org/obo/genepio/imports/specification_mint_import.owl" --output imports/specification_mint_import.owl
```