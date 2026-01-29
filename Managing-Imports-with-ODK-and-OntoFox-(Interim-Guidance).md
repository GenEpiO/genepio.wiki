We are in a transition period where some imports are managed via the **OBO Development Kit (ODK)** and others via **OntoFox**. Until migration is complete, please follow the guidelines below.

# TLDR

Managed by ODK now: CHEBI, RO, NCBITaxon (and any other imports explicitly listed in our ODK configuration).
Still using OntoFox: “General imports” and any source not yet declared in the ODK imports.yml or equivalent ODK config (genepio-odk.yaml).
How to tell? Run the make target; the --create-dirs output shows which directory trees ODK is creating/refreshing (ODK-managed) vs. which are left untouched (likely OntoFox-managed).

**What “Managed by ODK” Means**

For imports handled by ODK, we rely on the ODK workflow (ROBOT‑based) to: fetch upstream ontology release artifacts, extract/import only the terms we use (seed signatures), materialize the /imports/<SOURCE>-imports.owl files, and keep provenance metadata consistent.

**Currently managed by ODK:**
* CHEBI
* RO (Relation Ontology)
* NCBITaxon

You should not run OntoFox or edit OntoFox files for these sources. Some of ODK managed imports have OntoFox file artifacts that will remain until we are confident they are not longer needed as backup.

**What “Still Using OntoFox” Means**

For imports not yet set up under ODK (e.g., general imports), we continue to use OntoFox configuration files. OntoFox generates the import module(s) from term lists until those sources are migrated into ODK.

# Update Imports

## ODK-Managed Imports (step 1)

1. **Add or remove terms from the relevant seed list** (e.g., `src/ontology/imports/chebi_terms.txt`, etc.).  Example: Add "CHEBI:15379 and CHEBI:16301". Optionally, include a # comment that gives label information.
```
CHEBI:15379 # dioxygen
CHEBI:16301 # nitrite
```

## OntoFox-Managed Imports (step 1)

1. **Add or remove terms from the relevant seed list** (e.g., `src/ontology/imports/general_ontofox.txt`, etc.). Example: Add "ENVO:00002030, ENVO:00000873, and ENVO:01000252". Optionally, include a # comment that gives label information.
```
[Source ontology]
ENVO

[Low level source term URIs]
http://purl.obolibrary.org/obo/ENVO_00002030 # aquatic 
http://purl.obolibrary.org/obo/ENVO_00000873 # aquatic - freshwater
http://purl.obolibrary.org/obo/ENVO_01000252 # aquatic - freshwater - lake
```
_Note: If you want to add a new ontology to the list you will need to add more headers/information. You can follow examples executed for other existing OntoFox ontology imports or use https://ontofox.hegroup.org/ to generate the output._

## Refresh Imports (steps 2-4)
_Source:_ https://pato-ontology.github.io/pato/odk-workflows/UpdateImports/#refresh-imports

_prerequisite:_ ODK & Docker installed

2. **Navigate to the ontology directory.**
```
cd src/ontology
```

3. **To refresh all imports, run:**
```
sh run.sh make refresh
```

4. **To refresh a specific imports (e.g., chebi), run:**
```
sh run.sh make refresh-chebi
```