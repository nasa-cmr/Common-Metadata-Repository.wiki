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

* setup, build, install, run, test, deploy

The last one, as represented by the NGAP scripts, probably shouldn't be included ...

## Taxonomy for Current `lein` Aliases

This is for top-level only, from the main `project.clj` file:

```clj
    "kibit"
      ["modules" "kibit"]
    "eastwood"
      ["modules" "eastwood"]
    "lint"
      ["modules" "lint"]
    "check-deps"
      ["modules" "check-deps"]
    "deps-tree-conflicts"
      ["modules" "deps" ":tree"]
    "generate-static"
      ["modules" "generate-static"]
    "start-sqs-sns"
      ["shell"
       "dev-system/support/start-local-sqs-sns.sh"]
    "stop-sqs-sns"
      ["shell"
       "dev-system/support/stop-local-sqs-sns.sh"]
    "restart-sqs-sns"
      ["do"
        ["stop-sqs-sns"]
        ["start-sqs-sns"]]
    "repl"
      ["shell"
       "echo" "You need to be in the `dev-system` directory for that."]
    "test"
      ["modules" "test-out"]
    ;; Install tasks using up-stream .jar repos
    "install-no-clean!"
      ["modules" "do" "clean," "install,"]
    "install!"
      ["modules" "do" "clean," "install," "clean"]
    "install-with-content-no-clean!"
      ["modules" "do" "clean," "install," "generate-static,"]
    "install-with-content!"
      ["modules" "do" "clean," "install," "generate-static," "clean"]
    ;; Install tasks using nexus .jar repos proxy
    "internal-install-no-clean!"
      ["modules" "with-profile" "+internal-repos" "do" "clean," "install,"]
    "internal-install!"
      ["modules" "with-profile" "+internal-repos" "do" "clean," "install," "clean"]
    "internal-install-with-content-no-clean!"
      ["modules" "with-profile" "+internal-repos" "do" "clean," "install," "generate-static,"]
    "internal-install-with-content!"
      ["modules" "with-profile" "+internal-repos" "do" "clean," "install," "generate-static," "clean"]})
```

As with the scripts, all of these can be classed according to the same general groups:
 * setup, build, install, run, test, deploy

## Commands

With that, we're looking at the following command/subcommand structure:

```
$ cmr setup local
$ cmr setup db
```
```
$ cmr build jars
$ cmr build docker [all]
$ cmr build docker <app>|all
$ cmr build uberdocker
```
```
$ cmr install [all]
$ cmr install jars
$ cmr install docs
```
```
$ cmr run [all]
$ cmr run <app>
$ cmr run docker <app>|all
$ cmr run uberdocker
$ cmr run local marvel
$ cmr run local sqs-sns
```
```
$ cmr stop [all]
$ cmr stop <app>
$ cmr stop docker <app>|all
$ cmr stop uberdocker
$ cmr stop local marvel
$ cmr stop local sqs-sns
```
```
$ cmr test [all]
$ cmr test unit
$ cmr test integration
$ cmr test deps
$ cmr test lint
```

Additionally, we should support:

```
$ cmr git* (e.g., cmr git tag, cmr git log-latest, etc.)
$ cmr help
$ cmr version
```