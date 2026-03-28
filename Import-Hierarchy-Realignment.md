**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

This protocol governs the alignment of externally imported terms to the Core Ontology for Biology and Biomedicine (COB) upper‑level hierarchy utilized by The Open Biological and Biomedical Ontology Foundry (OBOF). GENEPIO has transitioned from the Basic Formal Ontology (BFO) to COB, and all imported external terms are expected to align with COB‑compatible structures. 

During import, upper‑level misalignments may occur when source ontologies have not yet transitioned to COB (or remain non‑OBOF compliant). In such cases, imported terms must be explicitly realigned within GENEPIO using OntoFox or ODK‑based workflows, rather than preserving the source ontology’s native hierarchy. If a non-COB/BFO term unexpected appears at the upper-level, this is likely an artifact resulting from importing from ontologies that have not yet transitioned to COB or are not OBOF ontologies. These cases can be resolved by following the "Hierarchy Realignment of Non-OBOF Compliant Ontologies" process below. In rare cases when a BFO term does not fit the current COB hierarchy (e.g. BFO:0000011), bring your case the Oc/Or curation meeting and/or slack channel.

The latest COB structure can be viewed [here](https://www.ebi.ac.uk/ols4/ontologies/cob).


# OBOF Ontologies

**RULE: Align Imported Terms to COB/BFO Hierarchies** 

**Example:** Upper-level BFO OBOF Ontologies, ontologies with non-OBOF intermediates that aren't needed, etc.

## OntoFox

1. **Open the `<ontology>_ontofox.txt` import file for the class you are realigning.** Example:

```
genepio\src\ontology\imports\general_ontofox.txt
```

2. **Find/add the line of code for class you are realigning.** Example:

```
http://purl.obolibrary.org/obo/GSSO_009479 # Culturally-specific gender identity
```

3. **Declare `subClassOf http://purl.obolibrary.org/obo/<CURIE>` in the line underneath the class.** Example:
```
http://purl.obolibrary.org/obo/GSSO_009479 # Culturally-specific gender identity
subClassOf http://purl.obolibrary.org/obo/COB_0000502 # Characteristic
```

4. **Refresh imports.** Click ([here](https://github.com/GenEpiO/genepio/wiki/Managing-Imports-with-ODK-and-OntoFox#refresh-imports-steps-2-3)) for details.

## ODK

_[Under Construction]_

# Non-OBOF Compliant Ontologies

_To determine whether you should proceed with the term you have found, follow the [internal evaluation protocol](https://docs.google.com/document/d/1UJbkBEbd39Ut28xjd5SJDiGIbejXSdxKh5FrpNuuRt4/edit?usp=sharing)._

**RULE: Align Imported Terms to COB/BFO Hierarchies** 

**Example:** NCI Thesaurus OBO Edition (NCIT)

For now, GENEPIO allows the import of some non‑OBO Foundry compliant ontologies on a case-by-case basis. Whether we will continue this practice is under active discussion. In the meantime, the rule is that we do not accept or preserve the native hierarchy of non‑OBO Foundry conformant ontologies. Instead, we import only the terms or lower‑level branches that are deemed compatible and fit them into the appropriate COB (or BFO) hierarchy within GENEPIO.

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

4. **Refresh imports.** Click ([here](https://github.com/GenEpiO/genepio/wiki/ODK-for-GENEPIO#refresh-imports)) for details.

## ODK

_[Under Construction]_

# Non-Ontology Resources

_To determine whether you should proceed with the term you have found, follow the [internal evaluation protocol](https://docs.google.com/document/d/1UJbkBEbd39Ut28xjd5SJDiGIbejXSdxKh5FrpNuuRt4/edit?usp=sharing)._

**RULE: Align Imported Terms to COB/BFO Hierarchies**

**Example:** Wikidata 

_[Under Construction: We need a protocol for pulling into a ROBOT import file (preferred) and adding directly to the edit via Protege. Example of a manually curated Wikidata ROBOT can be seen in the internal "2025 FOODON SSSOM Mappings" table; ask team for access.]_