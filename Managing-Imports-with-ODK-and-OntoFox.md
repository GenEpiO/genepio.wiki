**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---
We are in a transition period where some imports are managed via the **OBO Development Kit (ODK)** and others via **OntoFox**. Until migration is complete, please follow the guidelines below.

# TLDR

Managed by ODK now: OBI (and any other imports explicitly listed in our ODK configuration).
We are still using OntoFox for “General imports” and any source not yet declared in the ODK imports.yml or equivalent ODK config (genepio-odk.yaml).
How to tell? Run the make target; the `--create-dirs` output shows which directory trees ODK is creating/refreshing (ODK-managed) vs. which are left untouched (likely OntoFox-managed).

**What “Managed by ODK” Means**

For imports handled by ODK, we rely on the ODK workflow (ROBOT‑based) to: fetch upstream ontology release artifacts, extract/import only the terms we use (seed signatures), materialize the /imports/<SOURCE>-imports.owl files, and keep provenance metadata consistent.

**Currently managed by ODK:**
* OBI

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

## Refresh Imports (steps 2-3)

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

NOTE (2026-02-11): We aren't using `refresh-imports` or `refresh-<ontology>` as that has been failing to process the ODK txt imports.

# Hierarchy Realignment of Non-OBOF Compliant Ontologies

**RULE: Align Imported Terms to OBO/COB Hierarchies** 

For now, GENEPIO allows the import of some non‑OBO Foundry compliant ontologies. Whether we will continue this practice is under active discussion. In the meantime, the rule is that we do not accept or preserve the native hierarchy of non‑OBO Foundry conformant ontologies. Instead, we import only the terms or lower‑level branches that are deemed compatible and fit them into the appropriate COB (or BFO) hierarchy within GENEPIO.

Note: GENEPIO has transitioned from the Basic Formal Ontology (BFO) to the Core Ontology for Biology and Biomedicine (COB) upper-level structure. COB does contain BFO terms within it's structure, but if a BFO term unexpected appears at the upper-level this is likely an artifact resulting from importing from ontologies that have not yet transitioned to BFO.

## OntoFox

1. **Open the `<ontology>_ontofox.txt` import file for the class you are realigning.** Example:

```
genepio\src\ontology\imports\general_ontofox.txt
```

2. **Find/add the line of code for class you are realigning.** Example:

```
http://purl.obolibrary.org/obo/NCIT_C17828 # Biological Process
```

3. **Declare `subClassOf http://purl.obolibrary.org/obo/<CURIE>` in the line underneath the class.** Example:
```
http://purl.obolibrary.org/obo/NCIT_C17828 # Biological Process
subClassOf http://purl.obolibrary.org/obo/BFO_0000015 # process
```

4. **Refresh imports.**

## ODK

_[Under Construction]_

# Hierarchy Realignment of Non-Ontology Resources

**RULE: Align Imported Terms to OBO/COB Hierarchies**

_[Under Construction: We need a protocol for pulling into an import file (preferred) and adding directly to the edit via Protege]_