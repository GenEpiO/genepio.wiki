**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

# Overview

ID ranges are managed in [`genepio-idranges.owl`](https://github.com/GenEpiO/genepio/blob/master/src/ontology/genepio-idranges.owl). Curators are assigned their own range to work with when editing. These ranges can be used when editing manually (i.e., within Protégé) or semi-automated (i.e., within a ROBOT template). However, it is important to take caution when jumping between these two methods; when pulling IDs into a ROBOT template you need to be sure to update your "new entity preferences" so that when you return to Protégé you don't accidently used the IDs you pulled out. To avoid this scenario, we have a "RESERVED FOR MINTS" range (tracked in the [`GENEPIO_TERM ID Reservations`](https://docs.google.com/spreadsheets/d/1Ieo0jokfXBbWIQv32g5D5s7x8FIeh7f-gGX6qI6AhN0/edit#gid=198013327&range=A6)) that is dedicated to term ID reservations for automation purposes, or in some cases quick reservation times to meet a project deadline. For the protocol on how to use the "RESERVED FOR MINTS" range, refer to [`Protocol: Mint ID Reservation`](https://github.com/GenEpiO/genepio/wiki/Protocol:-Mint-ID-Reservation).

# Obtain an ID Range

If you are wanting your own range, and are currently a curator at the Center for Infectious Disease Genomics and One Health (CIDGOH), create a new ID range for yourself within [`genepio-idranges.owl`](https://github.com/GenEpiO/genepio/blob/master/src/ontology/genepio-idranges.owl) using a subset of the "ADDITONAL EDITOR" range. Don't forget to remove the range you have taken from the "ADDITIONAL EDITOR" values. We recommend you double check with the CIDGOH GenEpiO team for final vetting and approval before proceeding. If you are not part of the CIDGOH team and would like to request an ID range, please create a request using GenEpiO's GitHub [issues](https://github.com/GenEpiO/genepio/issues/new).

# Load Automatically from File

Once you have an assigned range, you can select it from the list of available ID ranges when you load GenEpiO in Protégé. There are a couple things you can do if you want to automate this step so that you don't have to select your ID range every time you load.

<p align="center"><img width="400" height="251" alt="protege username" src="https://github.com/user-attachments/assets/4cf4cf0f-585e-4279-b1f7-e2cf9c136e07" /></p>

***

**Option 1) Update Protégé username to match `genepio-idranges.owl` username.**

One option is to go to `Preferences` > `User details` > `User name` and then provide a `Use supplied user name:` that matches exactly with the name in `allocatedto:` for you within [`genepio-idranges.owl`](https://github.com/GenEpiO/genepio/blob/master/src/ontology/genepio-idranges.owl).

<p align="center"><img width="400" height="359" alt="protege menu user" src="https://github.com/user-attachments/assets/fc26ec24-8a68-49a4-a0b0-92d74b876d2d" /></p>

*** 

**Option 2) Update `genepio-idranges.owl` username to match your system.**

Alternatively, you can go to your range within [`genepio-idranges.owl`](https://github.com/GenEpiO/genepio/blob/master/src/ontology/genepio-idranges.owl) and change it to match your system name. If you system name isn't your full name, is also advisable to include your full name as comment so other curators can more easily identify you from your range.

<p align="center"><img width="400" height="302" alt="protege user" src="https://github.com/user-attachments/assets/62508765-fbea-465b-9600-d2b417780df4" /></p>

# Load Automatically from Protégé

Go to `File` > `Preferences...` > `New entities` and make sure you have the following settings:

**Entity IRI**
- `Start with` `Specified IRI:` http://purl.obolibrary.org/obo
- `Followed by:` `/`
- `Ends with:` `Auto-generated ID`

**Entity Label (for use with Auto-generated ID)**
- `Same as label renderer`

**Auto-generated ID**
- `Numeric (iterative)`
  - `Prefix:` GENEPIO_
  - `Digit count:` 7
  - `Start:` <your starting range>
  - `End:` <your ending range>
  - Optionally but recommended: enable `Remember last ID between Protégé sessions.`

<p align="center"><img width="400" height="410" alt="image" src="https://github.com/user-attachments/assets/ca6262c5-5798-446a-9d93-16ab064a2e9d" /></p>
