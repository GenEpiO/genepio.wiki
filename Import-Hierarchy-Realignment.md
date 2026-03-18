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