**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

# Overview

External imports bring in terms from non‑GENEPIO ontologies. We are currently transitioning from a mixed import system, where some imports are managed via the **OBO Development Kit (ODK)** and others via **OntoFox**, to a consolidated ODK-managed workflow. During transition, imports are managed either by ODK or OntoFox, but refreshed through the ODK build process. Until migration is complete, please follow the guidelines below.

## Import Management Modes

**ODK‑Managed External Imports**

Imports handled by ODK (ODK imports.yml or equivalent ODK config `genepio-odk.yaml`), for which we rely on the ODK workflow (ROBOT‑based) to: fetch upstream ontology release artifacts, extract/import only the terms we use (seed signatures), materialize the /imports/<SOURCE>-imports.owl files, and keep provenance metadata consistent. **ODK ROBOT-based import management does NOT include intermediate values; if you want to import a branch you will have to include each class on their own lines within the config file.**

**Currently managed by ODK:**
* ~~OBI~~
* ...any other imports explicitly listed in our ODK configuration

You should not run OntoFox or edit OntoFox files for these sources. Some of ODK managed imports have OntoFox file artifacts that will remain until we are confident they are not longer needed as backup. 

**OntoFox‑Managed External Imports**

For imports not yet set up under ODK (e.g., general imports), we continue to use OntoFox configuration files. OntoFox generates the import module(s) from term lists until those sources are migrated into ODK.

**How to Check?**

Run the make target; the `--create-dirs` output shows which directory trees ODK is creating/refreshing (ODK-managed) vs. which are left untouched (likely OntoFox-managed).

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
└── ontology/                 # Protocol workspace
    ├── run.sh                # ODK docker wrapper (DO NOT EDIT)
    └── imports/
        ├── *_terms.txt       # ODK-managed configs (EDITABLE)
        ├── *_ontofox.txt     # OntoFox-managed configs (EDITABLE)
        └── *_import.owl      # Generated external import OWLs for edit.owl (DO NOT EDIT)

imports/             
└── *_import.owl              # ODK-generated release import OWLs (DO NOT EDIT)
```



# Update Imports

## Quick Reference

**ODK‑Managed Import**

1. Edit `src/ontology/imports/*_terms.txt`.
2. Run ODK image via Docker Desktop.
3. Navigate to ODK wrapper script directory `src/ontology`.
4. Refresh imports by running `sh run.sh make`.

**OntoFox‑Managed Import**

1. Edit `src/ontology/imports/*_ontofox.txt`.
2. Run ODK image via Docker Desktop.
3. Navigate to ODK wrapper script directory `src/ontology`.
4. Refresh imports by running `sh run.sh make`.

## Step 1 - Update Import Configs

_Choose the "Step 1" appropriate for config file used to manage the external ontology you are updating the imports for._

**ODK-Managed Imports**

1. **Add or remove terms from the relevant config** (e.g., `src/ontology/imports/chebi_terms.txt`).
> Example: Add "CHEBI:15379 and CHEBI:16301". Optionally, include a # comment that gives label information.
```
CHEBI:15379 # dioxygen
CHEBI:16301 # nitrite
```

**OntoFox-Managed Imports**

1. **Add or remove terms from the relevant config** (e.g., `src/ontology/imports/general_ontofox.txt`).
> _Note: If you want to add a new ontology to the list you will need to add more headers/information. You can follow examples executed for other existing OntoFox ontology imports or use https://ontofox.hegroup.org/ to generate the output._

> Example: Add "ENVO:00002030, ENVO:00000873, and ENVO:01000252". Optionally, include a # comment that gives label information.
```
[Source ontology]
ENVO

[Low level source term URIs]
http://purl.obolibrary.org/obo/ENVO_00002030 # aquatic 
http://purl.obolibrary.org/obo/ENVO_00000873 # aquatic - freshwater
http://purl.obolibrary.org/obo/ENVO_01000252 # aquatic - freshwater - lake
```

## Step 2 - Refresh Imports

_prerequisite:_ ODK & Docker installed

2. **Run ODK image via Docker Desktop.**

3. **Navigate to the ODK wrapper script directory.**

`MacOS/Linux`
```
cd src/ontology
```

4. **Refresh all GENEPIO imports.**:

`MacOS/Linux`
```
sh run.sh make
```
> _NOTE (2026-02-11): We aren't using `refresh-imports` or `refresh-<ontology>` as that has been failing to process the ODK txt imports._




# Add New Imports

[to be written; note when to add a new one to general vs it's own (short answer is the size; which we also need to decide a threshold of)]

## Quick Reference

## Step-by-Step


# Troubleshooting

## Switching from ODK to OntoFox

1. **Update `src/ontology/genepio-odk.yaml` so that the ODK managed ontology is switched to use a custom import module.**

EXAMPLE - Before:
```
    - id: obi
      module_type: filter
```
EXAMPLE - After:
```
    - id: obi
      use_custom_import_module: TRUE
```

2. **Update `src/ontology/genepio.Makefile` to create the custom import module reference by `genepio-odk.yaml`.** You can copy-paste an existing import module and update the labels to match the intended ontology.

EXAMPLE:
```
# OBI
mirror/obi_import.owl:
	echo "No mirror for $@"

# Only fetches .owl if it doesn't exist or if .txt has later timestamp.
imports/obi_import.owl: imports/obi_ontofox.txt
	if [ $(IMP) = true ]; then curl -s -F file=@imports/obi_ontofox.txt -o $@ https://ontofox.hegroup.org/service.php; \
	$(ROBOT) reduce -i "$@" -r ELK --xml-entities -o "$@"; fi

.PRECIOUS: imports/obi_import.owl
```

3. **Refresh all GENEPIO imports.** This will generate an ontofox config file from the odk config file as well as update the target ontology import.owl:

`MacOS/Linux`
```
sh run.sh make
```