## Introduction

Currently, the CMR suite of libraries and applications is combined into a single, monolithic repository. 

#### A Physical View

A fresh clone (`git clone --depth 1 git@github.com:nasa/Common-Metadata-Repository.git`) has the following stats:

* Files: ~3,200
* LoC: ~643,000 (this includes everything in the repo)

For a Clojure project this is quite large. For big changes, we can have pull requests with *very* large diffs. This makes things hard on the reviewers and the tendency to lose one's concentration is much greater for those. Lack of discipline and moments of laziness can also result in a proliferation of unrelated commits/file changes making it into a branch.

#### A Dependencies View

When using CMR components from third-party project or when trying to start up a local CMR instance without using the bundled `dev-system` project, one may run across situations where a CMR component cannot be used without another component, even when there is no obvious dependency upon that component. Furthermore, when examining CMR system startup, there are early-starting components that depend upon later-starting components, causing cyclic dependencies.

There are historic reasons for this (I believe dating back to a pre-micro-services-based approach), but the ability to fix them has been inhibited by other conditions in the CMR, namely the hybrid mix of a services-based approach and a `.jar`-file-loading, library-based approach. Moving to a split set of repositories will provide supporting conditions for ultimately disentangling our rather complicated dependency tree.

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