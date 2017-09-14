# Heketi Release management
This page describes the Heketi project administrators release a version of Heketi.

* Create a branch from master called: `release/{number}`.
* The Dockerfile in the branch must be updated so that the Docker Hub build system creates the correct container from the appropriate branch:
    * Update the Heketi branch value of `HEKETI_BRANCH` in the Docker file `extras/docker/fromsource/Dockerfile` in the new branch.
* 