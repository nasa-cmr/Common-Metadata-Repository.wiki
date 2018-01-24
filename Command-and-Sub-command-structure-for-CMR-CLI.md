## Introduction

We're going to create a CMR CLI tool, aptly named `cmr`. This will live in the top-level of the CMR repo, thus deplecting the overloading of `dev-system` (i.e., it's `support` directory) with dev, CI/CD, and deployment responsibilities (it should only be dev).

## Taxonomy for Current Scripts

These are the current scripts:

```
$ ls -1 dev-system/support/
```
```
build-and-run-internal.sh
build-and-run.sh
build-and-test-ci.sh
build-for-container.sh
build-internal.sh
build.sh
install-marvel.sh
ngap-deploy-all.sh
ngap-deploy-legacy.sh
ngap-deploy.sh
setup_local_dev.sh
setup-oracle.sh
start-local-sqs-sns.sh
stop-local-sqs-sns.sh
tag.sh
```

They encompass the following areas:
* setting up a dev environment
* creating DB users and applying DB schema migrations 
* building the CMR as `.jar` files and installing them in local `~/.m2/repository`
* running a local CMR instance (all services in one JVM instance/OS process)
* running the full suite of unit and integration tests (against a running local CMR instance)
* running support services from `.jar` files (e.g., Marvel)
* building the CMR apps as individual Docker images
* running the CMR from Docker images (both all-in-one as well as a docker image for each app) 
* managing local Docker images for supporting services
* wrapping `git` commands
* obsolete NGAP deployment scripts

These could be further grouped as the following:

* setup, build, run, test, deploy

The last one, as represented by the NGAP scripts, probably shouldn't be included ...