The aim of the GenEpiO Consortium is to take advantage of consortium expertise and to distribute development among active members. We are expecting a more informal start-up in which participation can be as simple as submitting opinions and recommendations about GenEpiO terms and design by email.  As participation increases we anticipate the following working groups to coalesce, and the content of this document to be refined.
 
Our proposed organization of the new GenEpiO consortium is substantially inspired by the organizational material of both the OBO Foundry (OBOFoundry.org) and the Ontology for Biomedical Investigations (OBI, OBI-ontology.org).

To apply to the consortium, fill in the [Member Form](https://docs.google.com/forms/d/e/1FAIpQLSe5YLdbRN42lsehHu_EFEya134LsQ5TDRi11oXR8KBftpfoVQ/viewform)

##GenEpiO Leadership working group
 
The Leadership group ultimately maintains control of the GenEpiO ontology. It is tasked with:
 
- Setting limits to the content scope of GenEpiO
- Defining sub-domains of interest to GenEpiO (see Editorial working group domains)
- Defining and managing integration projects, e.g. AGROVOC or FoodEx2 integration
- Defining standards regarding levels of engagement (this document)
- Managing teleconference agendas, schedules and notes.  Currently teleconferences are on an ad-hoc basis.
- Outreach and Education
- Managing the membership list and genepio-announce and genepio email lists (https://groups.google.com/forum/#!forum/genepio-announce and https://groups.google.com/forum/#!forum/genepio)
 
The GenEpiO project arose from the need for standardized vocabulary to be applied in the IRIDA.ca rapid enteric pathogen sequencing and analysis project.  Stemming from this, currently the GenEpiO leadership group consists of IRIDA ontology group people:

- **William Hsiao** (BC Centre for Disease Control/UBC, IRIDA Project co-PI, GenEpiO PI))
- **Fiona Brinkman** (Simon Fraser University, IRIDA Project PI, GenEpiO co-PI)
- **Emma Griffiths** (Simon Fraser University, Ontology Project Co-ordinator)
- **Damion Dooley** (UBC, Lead Ontology Software Developer)
 
New Leadership work group members are being actively recruited. Interested individuals may self-nominate.

##GenEpiO Editorial working group
 
GenEpiO Editorial working group members can participate in a variety of ways:
 
- Discuss genomic epidemiology data modelling challenges
- Review / revise requests for new terms, terms to be imported or depreciated (incl. term replacement)
- Provide expertise in locating pertinent ontology resources (OBOFoundry family or other)
- As a leader or member of a particular **component ontology project**. Related to the IRIDA.ca project, the current leadership team has resources to incorporate the following component ontologies into GenEpiO:
    **Surveillance Ontology (SURVO)** will define key indicators of reportable disease surveillance systems
    **The Antibiotic Resistance Ontology (ARO)** detailing antibiotic-resistance genetic determinants, antibiotics and resistance phenotypes
    **The genetic Mobile Element Ontology (MOBIO)** will aid in tracking of horizontal gene transfer among pathogens
    **Food Ontology (FOODON)**, a stand-alone ontology now being developed at http://foodontology.github.io/foodon comprised of structured field-to-fork vocabulary for describing food and food production environments

- Provide domain expertise (participants will have access to a survey in which they can express their interests).  When a roster of participants with specialized knowledge is established, it will be easier to route term reviews to particular participants.

    - Pathology – infectious disease symptoms, diagnoses, diseases.
        - Tuberculosis
        - Campylobacter
        - Salmonella
        - Listeria
        - E. coli

    - Case epidemiology
        - Human (clinical)
        - Animal (veterinary)
        - Clinical details (Host characteristics – age, sex, disease, comorbidities)
        - Epidemiology Investigation / Outbreak behaviour
            - Cluster analysis
            - Case definitions
            - Transmission networks
            - Bacterial / viral transmission
            - Demographic statistics
            - Source attribution
            - Risk assessment
            - Regional expertise: USA / United Kingdom / Europe / Africa / Asia / Polynesia etc.

        - Genomics
                - Typing and taxonomy
                - Phylogeny
                - Evolutionary Surveillance
                    - Mobile Elements
                    - Antimicrobial resistance (AMR)

        - Sample collection
                - Food sampling and food categorization
                - Environmental sampling
                - Anatomical (human, animal and plant) products

        - Laboratory testing
                - Sequence data generation
                - Sequence based tests
                    - Next-generation sequencing tests
                - Non-sequence based tests
                - Quality assurance/control
                - Bioinformatics parameters (filtering, programs & versions, reference genomes, variant calling)


            - Data exchange and reporting
                - Electronic health records (EHR)
                - ISO standards

We look forward to having consortium members step forward to be editors in selected areas of interest above (or others we haven't thought of).

###New term request details

The implementation of a new term can require significant discussion to achieve consensus, therefore turn-around times will not be fixed. Stakeholders that need a new term can simply email it and its definition in to GenEpiO (preferably on the genepio forum), where it can be routed to the appropriate editor.  However, we encourage use of the standard web-driven ontology term revision or addition request form because it contains more detailed instructions that smooth the editorial cycle. Editors and others can themselves start term submissions here:
 
1. Go to the GenEpiO issue tracker https://github.com/GenEpiO/genepio/issues
1. Click on "New issue"
1. Fill in the “Term Request / Revision / Import Form” template
 
This form is drawn from the official OBI specification for term entry at: http://obi-ontology.org/page/OBI_term_guidelines; other metadata notes are at http://obi-ontology.org/page/OBI_Adding_New_Term_Policy.

###Term import request details

A request to integrate GenEpiO with (i.e. import) an existing term from another (preferably OBOFoundry) ontology should be carried out as per the instructions described on the issues page above.  Integration is performed according to MIEROT principles of term adoption (see http://purl.obolibrary.org/obo/obi/repository/trunk/docs/papers/MIREOT_ICBO2009/ICBOCameraReady.pdf).  (Currently an OWL format import file for each 3rd party ontology's subset of terms is created manually using the http://ontofox.hegroup.org service which operates on a text file input containing a short list of target term ids.  The OntoFox import files are included in GenEpiO github ontofox_input folder; and the generated OWL files are in the /imports/ folder.)

#Editorial life cycle

When a draft entry in GenEpiO has been entered, it will be given a "curation status" state described here: http://obi-ontology.org/page/OBI_Minimal_metadata, which is expected to move towards the "ready for release" status as editing is completed.  No other formal requirements exist here yet.
 
Ontology definition owes a great debt to traditional dictionary compilation, with a behind-the-scenes focus on keeping a record of a term’s editor, creation date and source(s).  There are a few differences.  Rather than state a term’s grammar, one focuses on the (OBO) semantics of a term - whether it refers to a process, or a persistent entity (material or immaterial) or one of its behavioural states, characteristics or observable qualities. Rather than state first known use of a term, one attributes the term or its definition to a source ontology, database or document. 
 
The textual definition of a term is expected to be in an Aristotelian form, which - if it sounds right – breeds subclasses; An A is a B which has a feature or differentia C.  “A Salmonella antigenic formula is an antigenic formula that is about a salmonella isolate.” It is expected that the Technical working group will translate this into BFO/OBI logical relations as much as possible.
 
Some terms may be amenable to successive definition enhancements over time.  For example, a term could start off as a relatively simple OBI "measurement datum" which involves recording a medical or scientific observation at some point in time, a "pH measurement" for example. The status can be updated to “ready for release”, but the term could also be further enriched over time with additional logical relations such as “'has measurement unit label' some pH”, an “'is about' acidity” relation, a specification of its lower and upper integer measurement bounds (0 - 14 usually), and even the stated implication that any measurement datum is associated with a date/time of observation.

###Resources

- Basic Formal Ontology website: http://ifomis.uni-saarland.de/bfo/
- The BFO book: https://mitpress.mit.edu/books/building-ontologies-basic-formal-ontology
- The NSIO guide is a good introduction to the library science perspective on controlled vocabularies: http://www.niso.org/apps/group_public/download.php/12591/z39-19-2005r2010.pdf
- A paper on integrating ontologies into the Eagle-i application: http://ceur-ws.org/Vol-833/paper14.pdf

##GenEpiO Technical working group
 
The GenEpiO Technical working group, composed of ontology and software developers, has the following responsibilities:
 
- Establish policies and guidelines to be implemented in ontology, application and website maintenance
- Maintain technical documentation
- Maintain GenEpiO ontology files
    - Release Management: Currently there is no formal schedule for GenEpiO releases.  Once the versioning/build system is complete, there will be a role for a release manager who is responsible for determining when a draft of GenEpiO is technically ready for publication.  Publishing the ontology will consist of compiling all the development ontology’s terms that have a ‘ready for release’ status and synchronizing its Github repository. The release policy will be informed by the OBI policy found here: http://obi-ontology.org/page/OBI_Release_Policy .
- Implement term definitions and logic, and solutions for data exchange
- Developing ontology-driven applications
 
It is expected that the Technical working group members are familiar with controlled vocabularies, BFO design principles, OBI terms, OWL ontology and formal logic.  

###Resources
- Technical discussion on units: https://sourceforge.net/p/obi/obi-terms/417/

##Consortium confidentiality
 
Occasionally, in developing ontology vocabulary, the situation arises where a consortium member has a form or document that contains useful ontology content but which is internal to the consortium member’s institution (the provider) or which contains personal information and so can only be offered for review with a contract that it not be shared beyond the GenEpiO Leadership, Editorial, or Technical groups.  If a GenEpiO working group has been made privy to data (incl. documents) that has not been declared public, it will not share the data (outside its group) unless consent is given by the provider, or the data content status has been verified by the provider as public.  If data has been declared public it will be assumed that there are no further authorization checks required for sharing it.
 
Normally a GenEpiO entry attributes the source of a term to its provider.  There may be cases where a provider does not wish to be acknowledged (for example where a provider wished to supply an internal document as an anonymous prototype), in which case GenEpiO will find another source definition, or will identify itself as the term source.  Normally this is not expected to be a problem because the editorial process will usually involve changes to term definition and potentially term label to fit the BFO standard; thus transforming any specific data source field into a generically applicable and acceptable field or concept.