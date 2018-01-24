## Introduction

Currently, the CMR suite of libraries and applications is combined into a single, monolithic repository. 

#### A Physical View

A fresh clone (`git clone --depth 1 git@github.com:nasa/Common-Metadata-Repository.git`) has the following stats:

* Files: ~3,200
* LoC: ~643,000 (this includes everything in the repo)

For a Clojure project this is quite large. For big changes, we can have pull requests with *very* large diffs. This makes things hard on the reviewers and the tendency to lose one's concentration is much greater for those. Lack of discipline and moments of laziness can also result in a proliferation of unrelated commits/file changes making it into a branch.

#### A Dependencies View

TBD

(notes about cyclic dependencies, hybrid services + library internal usage of CMR components, issues resulting in difficulties for using as separate components)

#### A Mental View

TBD

(notes about the current tendency to treat CMR as a black box, try-it-till-it-works, a hybrid services/library usage approach, not working with CMR as it is deployed in production, no accumulated experiences by most of dev team for running CMR as independent services and troubleshooting of related issues, etc.)

## Splitting the Repos

TBD

## Benefits of Split

TBD

## Difficulties from Split

TBD

## Mitigating Difficulties

TBD