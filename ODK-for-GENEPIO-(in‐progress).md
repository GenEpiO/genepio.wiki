_NOTES:_
- _If you’re using a different operating system and identifier OS‑specific steps that aren’t covered here, please share those so we can help future users in the same situation._
- _Command line inputs are preceded by the operating system they have been tested on (E.g._ `MacOS/Linux` _and/or_ `Windows` _)._
- _`Linux` users may have to append `sudo` in front of terminal command depending on the distro they use (e.g., Ubuntu would require `sudo`)._

# Introduction
“The [Ontology Development Kit (ODK)] is - a toolbox of various ontology related tools such as ROBOT, owltools, dosdp-tools and many more, bundled as a docker image - a set of executable workflows for managing your ontology's continuous integration, quality control, releases and dynamic imports” - source: https://incatools.github.io/ontology-development-kit/ (Accessed: 2026-02-05)
To elaborate, docker is a tool for creating, deploying, and running containers for applications. Containers are isolated environments, designed to have everything needed to run the target application, regardless of your local operating system (OS), dependencies, and libraries. A docker container is built from a blueprint called a docker image. The individuals who designed the ODK image specified an OS, dependencies, and libraries that work for the tools commonly used to manage ontologies. This streamlines the setup required for users to begin working with an ODK‑compatible ontology while ensuring your work follows OBO community norms.
There is lots of great guidance out there to help people get started with docker and ODK, some of which are mentioned under “Resources” below. The guidance you find here is specifically catered and simplified to support ontology curation and developer operations for GENEPIO.

# Getting Started

## Installing Docker
For more detailed steps (Windows and Mac/Linux users) refer to: [OBO Academy - Getting set up with Docker and the Ontology Development Kit](https://oboacademy.github.io/obook/howto/odk-setup/).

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
> EXAMPLE OUTPUT: `Docker version 11.1.1, build 1a1a111`

**Terminal**

[under construction - Damion has notes in foodon https://github.com/FoodOntology/foodon/wiki]

## Installing and Updating ODK

1. **Pull the ODK docker image using docker in your terminal.** This will take some time. You will  want to do this periodically to update your version of ODK.

`MacOS/Linux`
```
docker pull obolibrary/odkfull
```

2. You can **check and see your container docker is running** by listing all running docker containers:

`MacOS/Linux`
```
docker ps
```

> Example output:
> <br /> CONTAINER ID   IMAGE                COMMAND                  CREATED         STATUS         PORTS     NAMES

> NOTE: This is the expected output since no containers are running, at least for ODK purposes. The ODK container will be activated for use via the `run.sh` (aka `odk.sh`) wrapper script in the GENEPIO repository. 

3. To **see all containers**, regardless of whether they are running, use:

`MacOS/Linux`
```
docker ps -a
```
> Example output: 
> <br /> CONTAINER ID   IMAGE                COMMAND                  CREATED         STATUS         PORTS     NAMES
> <br /> 055a17a85efa   obolibrary/odkfull   "/usr/local/sbin/odk…"   5 minutes ago   Up 5 minutes             happy_gauss

# Running ODK

To run ODK in GENEPIO we will be using `run.sh` (also know as `odk.sh`), the wrapper script shipped with ODK ontology update. The wrapper script is used to invoke ODK via docker; i.e., we aren't entering the container ourselves we terminal, we are using `run.sh` to manage the input, output, and tool calls to the container. Consequently, the container will appear inactive unless you are running the wrapper script.

1. **Change your directory to the location of `run.sh`**; in GENEPIO that would be `src/ontology`. Example:

`MacOS/Linux`
```
cd ~/Documents/GitHub/genepio/src/ontology
```

2. **Check `run.sh` is working.** Example:

`MacOS/Linux`
```
sh run.sh robot --version
```
> Example output: 
> <br /> ROBOT version 1.9.8

3. **Use `sh run.sh [TOOL COMMANDS]`.** 

If you've gotten this far, congratulations! Now you can use ODK to invoke tools from the ODK toolkit!


## Rebuild GENEPIO

To rebuild/remake/refresh GENEPIO is to update any import files, based on their `[ontology]_ontofox.txt` or `[ontology]_terms.txt` files (for more information see: [Managing Imports with ODK and OntoFox](https://github.com/GenEpiO/genepio/wiki/Managing-Imports-with-ODK-and-OntoFox)), and regenerate `src/ontology/genepio.owl`. 

1. **Rebuild GENEPIO** (via `src/ontology/run.sh`):

`MacOS/Linux`
```
sh run.sh make
```
 

## ROBOT Commands

The general format for executing ROBOT commands using ODK (via `src/ontology/run.sh`) is shown below. For more information on the ROBOT tool and the commands it can perform, go to: https://robot.obolibrary.org. Additional guidance and tutorials are also available in the [OBO Academy OBook](https://oboacademy.github.io/obook/) under "Tutorials" > "Ontology Pipelines - ODK, ROBOT, etc".

`MacOS/Linux`
```
sh run.sh robot [ROBOT COMMANDS HERE]
```

EXAMPLE:
```
sh run.sh robot export --input genepio.owl --header "ID|LABEL|SYNONYMS" --export genepio_terms.csv
```

For more GENEPIO specific curation examples go to [WIKI LINK HERE].