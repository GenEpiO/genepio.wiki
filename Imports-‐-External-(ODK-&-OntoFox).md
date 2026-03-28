**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

# Overview

External imports bring in terms from non‑GENEPIO ontologies. We are currently transitioning from a mixed import system, where some imports are managed via the **OBO Development Kit (ODK)** and others via **OntoFox**, to a consolidated ODK-managed workflow. During transition, imports are managed either by ODK or OntoFox, but refreshed through the ODK build process. Until migration is complete, please follow the guidelines below.

# Import Management Modes

**ODK‑Managed External Imports**

Imports handled by ODK (ODK imports.yml or equivalent ODK config `genepio-odk.yaml`), for which we rely on the ODK workflow (ROBOT‑based) to: fetch upstream ontology release artifacts, extract/import only the terms we use (seed signatures), materialize the /imports/<SOURCE>-imports.owl files, and keep provenance metadata consistent.

**Currently managed by ODK:**
* OBI
* ...any other imports explicitly listed in our ODK configuration

You should not run OntoFox or edit OntoFox files for these sources. Some of ODK managed imports have OntoFox file artifacts that will remain until we are confident they are not longer needed as backup. 

**OntoFox‑Managed External Imports**

For imports not yet set up under ODK (e.g., general imports), we continue to use OntoFox configuration files. OntoFox generates the import module(s) from term lists until those sources are migrated into ODK.

**How to Check?**

Run the make target; the `--create-dirs` output shows which directory trees ODK is creating/refreshing (ODK-managed) vs. which are left untouched (likely OntoFox-managed).

# External vs Internal Imports

**The current protocol is for external import management.** See the navigation pane on the right hand side of the wiki for the internal ROBOT-based imports protocol.

**External imports** are imports drawn from ontologies that are not GENEPIO. These are typically maintained as static import tables; i.e., they are managed as separate external files and are not merged into the main GENEPIO OWL files. This approach helps preserve clear boundaries between GENEPIO content and externally governed vocabularies. 

**Internal imports** originate from within the GENEPIO ecosystem. Depending on the nature and stability of the terms involved, these imports may either remain as static imports or be merged directly into the primary GENEPIO OWL files. The decision is based on what is most appropriate for long‑term maintenance, governance, and reuse of the terms in question.

# Relevant Repository Structure Paths

```
src/ontology/
├── imports/
│   ├── *_terms.txt       # ODK-managed configs - EDITABLE
│   ├── *_ontofox.txt     # OntoFox-managed configs - EDITABLE
│   ├── *-imports.owl     # ROBOT Generated import OWL files for reference by edit.owl - DO NOT EDIT
imports/                  
│   ├── *-imports.owl     # ODK Generated import OWL files for full.owl - DO NOT EDIT
```

# Update Imports

## Quick Reference

**ODK‑Managed Import**

> 1. Edit *_terms.txt
> 2. Navigate to ODK wrapper script directory.
> 3. Run `sh run.sh make`

**OntoFox‑Managed Import**

> 1. Edit *_ontofox.txt
> 2. Navigate to ODK wrapper script directory.
> 3. Run `sh run.sh make`

## Step 1 - Update Import Seed Files

**Choose the "Step 1" appropriate for config file used to manage the external ontology you are updating the imports for.**

### **ODK-Managed Imports**

1. **Add or remove terms from the relevant seed list** (e.g., `src/ontology/imports/chebi_terms.txt`, etc.).
> Example: Add "CHEBI:15379 and CHEBI:16301". Optionally, include a # comment that gives label information.
```
CHEBI:15379 # dioxygen
CHEBI:16301 # nitrite
```

### **OntoFox-Managed Imports**

1. **Add or remove terms from the relevant seed list** (e.g., `src/ontology/imports/general_ontofox.txt`, etc.).
> Example: Add "ENVO:00002030, ENVO:00000873, and ENVO:01000252". Optionally, include a # comment that gives label information.
```
[Source ontology]
ENVO

[Low level source term URIs]
http://purl.obolibrary.org/obo/ENVO_00002030 # aquatic 
http://purl.obolibrary.org/obo/ENVO_00000873 # aquatic - freshwater
http://purl.obolibrary.org/obo/ENVO_01000252 # aquatic - freshwater - lake
```
_Note: If you want to add a new ontology to the list you will need to add more headers/information. You can follow examples executed for other existing OntoFox ontology imports or use https://ontofox.hegroup.org/ to generate the output._

## Step 2 - Refresh Imports

_prerequisite:_ ODK & Docker installed

2. **Navigate to the ODK wrapper script directory.**

`MacOS/Linux`
```
cd src/ontology
```

3. **Refresh all GENEPIO imports.**:

`MacOS/Linux`
```
sh run.sh make
```

_NOTE (2026-02-11): We aren't using `refresh-imports` or `refresh-<ontology>` as that has been failing to process the ODK txt imports._
