## Introduction

Before making a repository split, it would be good to have a clear mental model of the the current state of CMR, the desired outcome, and the chosen path to get from one to the other. A good mental model of a system should result in an equally good and consistent combination of code, file and resource organization, and related tooling. While many of the issues in the code representation of the CMR aim to be fixed in the process of splitting the repo into many, some of the layout issues can be addressed ahead of time and first steps may be the made improving the tooling situation. Furthermore, doing so will provide greater clarity around the operation of CMR as a whole and will help inform critical aspects of weaving the split repos together in an umbrella project.

## Preparatory Organizational Changes

#### Problems

While library and apps are well organized into their own subprojects, there is no clear delineation of the following:
 * CI/CD-specific code
 * developer-environment-specific code
 * Deployment-specific code

Rather, these are all mixed up in a combination of top-level `lein` aliases and docs and `dev-system` aliases, scripts, and docs.

#### Solutions

 * Define and build consensus on top-level CMR functionality
 * Define and build consensus on developer system functionality
 * Define and build consensus on CI/CD functionality
 * Move top-level functionality into new home and update docs accordingly
 * Move CI/CD functionality into new home and update docs accordingly
 * Isolate dev-only functionality in `dev-system` and update docs accordingly

## Preparatory Tooling Changes

#### Problems

 * There are many CMR scripts, some with duplicate functionality (and subsequent bit rot)
 * Most of these are in `dev-system/support` but not all of them relate to a development system
 * We are lacking a clear home for new scripting functionality

#### Solutions

 * Create a new `cmr` script that will act as the source of truth for all CMR CLI tasks/operations
   * This script will be the new home for current bash scripts as well as wrap our `lein` aliases (when the JVM is needed)
docs on how to use
 * Propose command and sub-command structure for new `cmr` tool
   * Ensure that the new `cmr` tool distinguishes between dev, build, CI/CD, and deployments tasks
 * Move existing bash scripts into the appropriate top-level locations (organized according to the agreed upon command structure) and then source these in `bin/cmr`
 * Create a Bash auto-completion file for the newly available `cmr` script and its subcommands and update 