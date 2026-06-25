**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

_NOTE: `Linux` users may have to append `sudo` in front of terminal command depending on the distro they use (e.g., Ubuntu would require `sudo`)._

# GENEPIO Stable ODK Version
> [!CAUTION]
> **GENEPIO is only guaranteed to be stable with the ODK version specified below.** 
* [**ODK 1.6.1**](https://github.com/INCATools/ontology-development-kit/releases/tag/v1.6.1)

**Before running the Makefile, ensure the Docker container is using the GENEPIO‑supported stable ODK image.** If this is not set, ODK will default to pulling the latest release, which is not guaranteed to be compatible with GENEPIO.

**When you are not using the latest ODK release**, always prefix ODK commands with the GENEPIO stable version tag (`ODK_TAG=v#.#.#`). For clarity and consistency, this tag has been added to all command‑line examples unless the latest ODK version is explicitly required. **You do NOT need to include the tag for the stable release** because it has been declared in the [`run.sh.conf`](https://github.com/GenEpiO/genepio/blob/master/src/ontology/run.sh.conf).

# Introduction
“The [Ontology Development Kit (ODK)] is - a toolbox of various ontology related tools such as ROBOT, owltools, dosdp-tools and many more, bundled as a docker image - a set of executable workflows for managing your ontology's continuous integration, quality control, releases and dynamic imports” - https://incatools.github.io/ontology-development-kit/ (Accessed: 2026-02-05)

To elaborate, docker is a tool for creating, deploying, and running containers for applications. Containers are isolated environments, designed to have everything needed to run the target application, regardless of your local operating system (OS), dependencies, and libraries. A docker container is built from a blueprint called a docker image. The individuals who designed the ODK image specified an OS, dependencies, and libraries that work for the tools commonly used to manage ontologies. This streamlines the setup required for users to begin working with an ODK‑compatible ontology while ensuring your work follows OBO community norms.
There is lots of great guidance out there to help people get started with docker and ODK, some of which are mentioned under “Resources” below. The guidance you find here is specifically catered and simplified to support ontology curation and developer operations for GENEPIO.

# Getting Started

## Installing Docker
For more detailed steps (Windows and Mac/Linux users) refer to: [OBO Academy - Getting set up with Docker and the Ontology Development Kit](https://oboacademy.github.io/obook/howto/odk-setup/). The following is guidance on installing the application from a browser; for guidance on installing using terminal go to the [dockerdocs](https://docs.docker.com/desktop/). The ODK docker image requires Docker Engine version 20.10.8 or greater for v1.3.1. (source: https://github.com/INCATools/ontology-development-kit).

**Docker Desktop**

1. **Go to: https://www.docker.com/products/docker-desktop/**
2. **Download for your OS (Windows, macOS, Linux)**
3. **Install and start Docker Desktop**
4. **Complete setup**
     - _Accept the “Docker Subscription Service Agreement” or you will not be able to proceed_
     - _Use recommended or custom settings_
     - _Create an account, login, or select the skip option_
5. **Ensure Docker is running by opening terminal and entering:**

`MacOS/Linux` `Windows`
```
docker –-version
```

***
## Installing ODK

[UNDER CONSTRUCTION]

1. **Run `sh run.sh make odkversion`.**
> If you do not have the stable GENEPIO ODK prepared the makefile will automatically pull it from docker and then run your command.
> Example output:
```
Unable to find image 'obolibrary/odkfull:v1.6.1' locally
v1.6.1: Pulling from obolibrary/odkfull
...
```

**Quick Reference**
1. Pull the ODK docker image.
2. Check to see docker container is running (optional).

**Step-by-Step**

1. **Pull the ODK docker image using docker in your terminal.** This will take some time. You will  want to do this periodically to update your version of ODK. Make sure pull the [GENEPIO stable ODK version](https://github.com/GenEpiO/genepio/wiki/ODK-for-GENEPIO#genepio-stable-odk-version) declared at the top of this wiki page.

`MacOS/Linux`
```
docker pull obolibrary/odkfull:v1.6.1
```

2. **You can check and see your container docker is running** by listing all running docker containers:

`MacOS/Linux`
```
docker ps
```
```
EXAMPLE OUTPUT:
CONTAINER ID   IMAGE                COMMAND                  CREATED         STATUS         PORTS     NAMES
```

> NOTE: This is the expected output since no containers are running, at least for ODK purposes. The ODK container will be activated for use via the `run.sh` (aka `odk.sh`) wrapper script in the GENEPIO repository. 

3. **To see all containers**, regardless of whether they are running, use:

`MacOS/Linux`
```
docker ps -a
```
```
EXAMPLE OUTPUT:
CONTAINER ID   IMAGE                COMMAND                  CREATED         STATUS         PORTS     NAMES
055a17a85efa   obolibrary/odkfull   "/usr/local/sbin/odk…"   5 minutes ago   Up 5 minutes             happy_gauss
```


***
## Updating ODK

> [!CAUTION]
> This should only be done by experienced GENEPIO developers.

**Quick-Reference**

1. Check to see if your current ODK version is out of date with the [latest release](https://github.com/INCATools/ontology-development-kit/releases/latest).
2. Start a new branch ([branch tag pattern](https://github.com/GenEpiO/genepio/wiki/ODK-for-GENEPIO#genepio-stable-odk-version)).
3. Pull the ODK docker image using docker in your terminal.
4. Check the [latest release notes](https://github.com/INCATools/ontology-development-kit/releases/latest) to see if you have pulled a "point release" or a "major release". Make sure to at least review the highlights.
5. If this is a major release, recompile the ODK Makefile.
6. Load GENEPIO and have a quick check to see that things are as expected.

**Step-by-Step**

1. **Check to see if your current ODK version is out of date with the [latest release](https://github.com/INCATools/ontology-development-kit/releases/latest).**

`MacOS/Linux` : Latest ODK
```
sh run.sh make odkversion
```

2. **Start a new branch dedicated to updating the ODK version; use the appropriate [branch tag pattern](https://github.com/GenEpiO/genepio/wiki/ODK-for-GENEPIO#genepio-stable-odk-version).**


3. **Pull the ODK docker image using docker in your terminal.** This will take some time. 

`MacOS/Linux`
```
docker pull obolibrary/odkfull:latest
```

4. **Check the [latest release notes](https://github.com/INCATools/ontology-development-kit/releases/latest) to see if you have pulled a "point release" or a "major release".** Make sure to at least review the highlights. You don't need to do anything further for a point release, but a major release will have specific instructions for how the repo should be updated. Bring a major release repository update to the attention of the GENEPIO dev team before pushing any changes.

5. [Under Construction - may need to include `sh run.sh make clear` step.]

6. **If this is a major release, you'll need to recompile the ODK Makefile using the follow command as described in the release notes.** This is NOT NECESSARY for point releases.

```
sh run.sh update_repo
```

7. **Load GENEPIO and have a quick check to see that things are as expected.** E.g., Direct imports are present, Classes have labels, only see the expected COB/BFO classes at the top level, etc.

***
# Running ODK

**Quick Reference**

1. Change your directory to the location of `run.sh`
2. Check `ODK_TAG=v#.#.# run.sh` is working (optional).
3. Use `ODK_TAG=v#.#.# sh run.sh [TOOL COMMANDS]`.

**Step-by-Step**

To run ODK in GENEPIO we will be using `run.sh` (also know as `odk.sh`), the wrapper script shipped with ODK ontology update. The wrapper script is used to invoke ODK via docker; i.e., we aren't entering the container ourselves we terminal, we are using `run.sh` to manage the input, output, and tool calls to the container. Consequently, the container will appear inactive unless you are running the wrapper script.

1. **Change your directory to the location of `run.sh`**; in GENEPIO that would be `src/ontology`. Example:

`MacOS/Linux`
```
cd ~/Documents/GitHub/genepio/src/ontology
```

2. **Check `run.sh` is working.** Example:

`MacOS/Linux`
```
ODK_TAG=v#.#.# sh run.sh robot --version
```

3. **Use `ODK_TAG=v#.#.# sh run.sh [TOOL COMMANDS]`.** 

If you've gotten this far, congratulations! Now you can use ODK to invoke tools from the ODK toolkit!

***
## Refresh Imports

**Refresh all GENEPIO imports.** Here we are refreshing import files, based on changes to their `[ontology]_ontofox.txt` or `[ontology]_terms.txt` specification files (for more information see the wikipage: [Imports ‐ External (ODK & OntoFox)](https://github.com/GenEpiO/genepio/wiki/Imports-%E2%80%90-External-(ODK-&-OntoFox)). This will only run over changed files.

`MacOS/Linux`
```
ODK_TAG=v#.#.# sh run.sh make
```

NOTE (2026-02-11): We aren't using `refresh-imports` or `refresh-<ontology>` as that has been failing to process the ODK txt imports.

***
## Rebuild

**Rebuild/remake GENEPIO is to regenerate `src/ontology/genepio.owl`, including refreshing any import files.**

`MacOS/Linux`
```
ODK_TAG=v#.#.# sh run.sh make
```
***
## Prepare Release

To run the entire automated ODK release pipeline. This assembles, builds, and reasons over ontology components before copying the release files to the top-level directory.

**Make a new GENEPIO release, including refreshing imports**:

`MacOS/Linux`
```
ODK_TAG=v#.#.# sh run.sh make prepare_release
```

**Make a new GENEPIO release, without refreshing imports**:

`MacOS/Linux`
```
ODK_TAG=v#.#.# sh run.sh make IMP=false prepare_release
```

**Then, you'll need to prepare a [GitHub release](https://github.com/GenEpiO/genepio/releases).** Include the `GenEpiO v#.#` label, `v#.#` tag, and an overarching description of the changes that occurred in the commits.

***
## ROBOT Commands

The general format for executing ROBOT commands using ODK (via `src/ontology/run.sh`) is shown below. **For more GENEPIO specific curation examples go to [WIKI LINK HERE].** For more information on the ROBOT tool and the commands it can perform, go to: https://robot.obolibrary.org. Additional guidance and tutorials are also available in the [OBO Academy OBook](https://oboacademy.github.io/obook/) under "Tutorials" > "Ontology Pipelines - ODK, ROBOT, etc".

`MacOS/Linux`
```
ODK_TAG=v#.#.# sh run.sh robot [ROBOT COMMANDS HERE]
```

EXAMPLE:
```
ODK_TAG=v#.#.# sh run.sh robot export --input genepio.owl --header "ID|LABEL|SYNONYMS" --export genepio_terms.csv
```

# [Makefile](https://github.com/GenEpiO/genepio/blob/master/src/ontology/Makefile) Command Reference

The command reference from `genepio/src/ontology/Makefile` that are invoked by `sh run.sh make`. When no target is declared (e.g. `sh run.sh make` on it's own), it executes the default goal defined by the makefile.

**ODK 1.6.1**

```
Core commands:
* prepare_release:	Run the entire release pipeline. Use make IMP=false prepare_release to avoid rerunning the imports
* prepare_release_fast:	Run the entire release pipeline without refreshing imports, recreating components or recompiling patterns.
* update_repo:		Update the ODK repository setup using the config file genepio-odk.yaml (DEPRECATED)
* test:			Running all validation tests
* test_fast:		Runs the test suite, but without updating imports or components
* odkversion:		Show the current version of the ODK Makefile and ROBOT.
* clean:		Delete all temporary files
* help:			Print ODK Usage information
* public_release:	Uploads the release file to a release management system, such as GitHub releases. Must be configured.


Imports management:
* refresh-imports:			Refresh all imports and mirrors.
* recreate-components:			Recreate all components.
* no-mirror-refresh-imports:		Refresh all imports without downloading mirrors.
* refresh-imports-excluding-large:	Refresh all imports and mirrors, but skipping the ones labelled as 'is_large'.
* refresh-%:				Refresh a single import, i.e. refresh-go will refresh 'imports/go_import.owl'.
* no-mirror-refresh-%:			Refresh a single import without updating the mirror, i.e. refresh-go will refresh 'imports/go_import.owl'.
* mirror-%:				Refresh a single mirror.

Editor utilities:
* validate_idranges:	Make sure your ID ranges file is formatted correctly
* normalize_src:	Load and save your genepio-edit file after you to make sure its serialised correctly
* explain_unsat:	If you have unsatisfiable classes, this command will create a markdown file (tmp/explain_unsat.md) which will explain all your unsatisfiable classes
* validate-all-tsv:	Check all your tsv files for possible problems in syntax. Use ALL_TSV_FILES variable to list files
* validate-tsv:		Check a tsv file for syntactic problems with tsvalid. Use TSV variable to pass filepath, e.g. make TSV=../my.tsv validate-tsv.
* release_diff:	Create a diff between the current release and the new release

Additional build commands (advanced users)
* all:			Run the entire pipeline (like prepare_release), but without copying the release files to the release directory.
* all_subsets:		Build all subsets
* custom_reports:	Generate all custom sparql reports you have configured in your genepio-odk.yaml file.
* all_assets:		Build all assets
* show_assets:		Print a list of all assets that would be build by the release pipeline
* all_mappings:		Update all SSSOM mapping sets

Additional QC commands (advanced users)
* robot_reports:	Run all configured ROBOT reports
* validate_profile_%:	Run an OWL2 DL profile validation check, for example validate_profile_genepio-edit.owl.
* reason_test: Run a basic reasoning test

Examples: 
* sh run.sh make IMP=false prepare_release
* sh run.sh make test

Tricks:
* To forcefully rebuild a target even if nothing has changed, either
  invoke the 'clean' target (which will wipe out intermediate files)
  or touch a file that your target depends on (typically the -edit file).
* Use the IMAGE parameter to the run.sh script to use a different image like odklite
* Use ODK_DEBUG=yes sh run.sh make ... to print information about timing and debugging

Updating the repository:
(to apply changes to the ODK configuration or switch to a newer ODK version)
* sh run.sh update_repo
```