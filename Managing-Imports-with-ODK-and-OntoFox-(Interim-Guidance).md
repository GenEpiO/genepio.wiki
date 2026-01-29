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

## ODK-Managed Imports

1. **Add or remove terms from the relevant seed list** (e.g., `src/ontology/imports/chebi_terms.txt`, etc.), or from the consolidated seed configuration (e.g., `genepio-odk.yaml`).
2. **Run:**
`make refresh-imports`
3. **Validate:**
`make test`

## OntoFox-Managed Imports

