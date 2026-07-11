**UNDER DEVELOPMENT**

A Simple Standard for Sharing Ontology Mappings (SSSOM) is a community-driven file format for connecting synonyms from different datasets. SSSOM handles both semantic and purely textual synonym types. 

This wiki page describes how to create and use SSSOM files in the context of GENEPIO. The full documentation for SSSOM models and use cases can be found at https://mapping-commons.github.io/sssom/dev/spec-model/. 

# Creating an SSSOM TSV

The full documentation for the TSV serialisation can be found at https://mapping-commons.github.io/sssom/dev/spec-formats-tsv/. This is a condensed version for GENEPIO.

## The metadata block
```
#curie_map:																																															
#  BCIO: https://www.bciosearch.org/BCIO_																																															
#  GENEPIO: http://purl.obolibrary.org/obo/GENEPIO_																																															
#  NCIT: http://purl.obolibrary.org/obo/NCIT_																																															
#  OMRSE: http://purl.obolibrary.org/obo/OMRSE_																																															
#  semapv: https://w3id.org/semapv/vocab/																																															
#  skos: "http://www.w3.org/2004/02/skos/core#"																																															
#  orcid: https://orcid.org/																																															
#mapping_set_id: genepio_ncit_replacement																																															
#mapping_set_description: SSSOM serialization of mappings for NCIT term replacements in GENEPIO.																																															
#license: https://creativecommons.org/licenses/by/4.0/																																															
#mapping_date: 2026-05-27																																															
#creator_id:																																															
#  - "orcid:0000-0002-0548-891X"
```
#curie_map:																																															
#  BCIO: https://www.bciosearch.org/BCIO_																																															
#  GENEPIO: http://purl.obolibrary.org/obo/GENEPIO_																																															
#  NCIT: http://purl.obolibrary.org/obo/NCIT_																																															
#  OMRSE: http://purl.obolibrary.org/obo/OMRSE_																																															
#  semapv: https://w3id.org/semapv/vocab/																																															
#  skos: "http://www.w3.org/2004/02/skos/core#"																																															
#  orcid: https://orcid.org/																																															
#mapping_set_id: genepio_ncit_replacement																																															
#mapping_set_description: SSSOM serialization of mappings for NCIT term replacements in GENEPIO.																																															
#license: https://creativecommons.org/licenses/by/4.0/																																															
#mapping_date: 2026-05-27																																															
#creator_id:																																															
#  - "orcid:0000-0002-0548-891X"
```
mapping_set_id
- SSSOM requirements: https://mapping-commons.github.io/sssom/dev/mapping_set_id/
- Relevant Git issue: https://github.com/mapping-commons/sssom/issues/543

## The content

# Implementing the SSSOM TSV in GENEPIO

To implement the TSV in GENEPIO, we first need to convert the SSSOM file to an OWL file.

# Resources
- SSSOM Website: https://mapping-commons.github.io/sssom/dev/spec-model/
- SSSOM publication
- Chris Mungall's blog post