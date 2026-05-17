This page provides guidance for diagnosing and resolving common build failures in the GENEPIO ODK pipeline.

# Inferred equivalence errors
If ROBOT reports an “inferred equivalency,” it means two classes are still logically identical in the generated file, regardless of metadata changes. When template or TSV edits don’t resolve the issue, inspect the built `genepio-edit.owl` directly and manually remove the offending equivalence axioms from the intermediate component file; this can unblock the pipeline so you can regenerate clean OWL from corrected templates. Always verify the regenerated OWL to confirm the equivalence is gone at the axiom level.

# Template deletions not taking effect
Changes to templates do not always retroactively address classes and axioms already materialized in intermediate component files. If an unwanted entities persist, you must locate and remove it in the relevant component file as well; otherwise it will continue to be merged into the final ontology during the build. After cleaning both the template input and the component file, rerun the pipeline and check to ensure the deletion is preserved.