**UNDER DEVELOPMENT**

A Simple Standard for Sharing Ontology Mappings (SSSOM) is a community-driven file format for connecting synonyms from different datasets. SSSOM handles both semantic synonyms (with CURIEs) and purely textual synonyms (without CURIEs). 

This wiki page describes how to create and use SSSOM files in the context of GENEPIO. The full documentation for SSSOM models and use cases can be found at https://mapping-commons.github.io/sssom/dev/spec-model/. 

# Creating an SSSOM TSV

The full documentation for the TSV serialisation can be found at https://mapping-commons.github.io/sssom/dev/spec-formats-tsv/. This is a condensed version for GENEPIO.

The SSSOM file consist of two sections: the metadata block at the start of the document, and the content block underneath it.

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
For your own SSSOM file, copy the above block into an empty TSV file. Customize it by modifying the values for each of the keys. For ``curie_map``, keep the lines for ``GENEPIO``, ``semapv``, ``skos``, and ``orcid`` as they are (you'll always need these), and change the others to match the CURIEs you're referencing in the content block.

More information about each of the keys in the metadata block can be found on the SSSOM site. Here's the link to information about ``curie_map``: https://mapping-commons.github.io/sssom/dev/curie_map/. Change ``curie_map`` in the URL to any other key in the metadata block to reach the info page for that key.

**mapping_set_id**: I was confused by ``mapping_set_id`` at first, so here are some notes and a link to a Git issue about it. Ideally the value for ``mapping_set_id`` is a resolvable, globally unique, permanent link to the SSSOM file. My SSSOM file doesn't have a permanent URL at the time of writing because it hasn't been merged into the main branch yet. As such, I've opted to use a non-resolvable string identifier for ``mapping_set_id`` (at least for now).
- SSSOM requirements: https://mapping-commons.github.io/sssom/dev/mapping_set_id/
- Relevant Git issue: https://github.com/mapping-commons/sssom/issues/543

## The content

# Implementing the SSSOM TSV in GENEPIO

To implement the TSV in GENEPIO, we first need to convert the SSSOM file to an OWL file.

# Resources
- SSSOM Website: https://mapping-commons.github.io/sssom/dev/spec-model/
- SSSOM publication
- Chris Mungall's blog post