# Heketi Release management
This page describes the Heketi project administrators release a version of Heketi.

#### Create new branch
Create a branch from master called: `release/{number}`.

#### Update Docker file
The Dockerfile in the branch must be updated so that the Docker Hub build system creates the correct container from the appropriate branch:
* Update the Heketi branch value of `HEKETI_BRANCH` in the Docker file `extras/docker/fromsource/Dockerfile` in the new branch.

#### Updating Docker Hub
* Go to [Docker Hub](https://hub.docker.com/), and click on the the `heketi` team.
* Go to `heketi/heketi`
* Click on `Build Settings`
* Hit the `+` sign to add a new branch:
    * Name: `release/{number}`
    * Dockerfile: `extras/docker/fromsource`
    * Tag: `{number}`
* If the team is confident to release the new version, they will update the `latest` tag so that the _Name_ is set to the new branch name of `release/{number}`.