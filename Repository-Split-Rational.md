## Introduction

Currently, the CMR suite of libraries and applications is combined into a single, monolithic repository. As a result we, the CMR developers tend to treat the CMR codebase as an indivisible whole, rather than a collections of decoupled components. This page describes the motivation for addressing this, which is only one of several contributing factors keeping CMR components too tightly coupled.

#### A Physical View

A fresh clone (`git clone --depth 1 git@github.com:nasa/Common-Metadata-Repository.git`) has the following stats:

* Files: ~3,200
* LoC: ~643,000 (this includes everything in the repo)

For a Clojure project this is quite large. For big changes, we can have pull requests with *very* large diffs. This makes things hard on the reviewers and the tendency to lose one's concentration is much greater for those. Lack of discipline and moments of laziness can also result in a proliferation of unrelated commits/file changes making it into a branch.

#### A Dependencies View

When using CMR components from third-party project or when trying to start up a local CMR instance without using the bundled `dev-system` project, one may run across situations where a CMR component cannot be used without another component, even when there is no obvious dependency upon that component. Furthermore, when examining CMR system startup, there are early-starting components that depend upon later-starting components, causing cyclic dependencies.

There are historic reasons for this (I believe dating back to a pre-micro-services-based approach), but the ability to fix them has been inhibited by other conditions in the CMR, namely the hybrid mix of a services-based approach and a `.jar`-file-loading, library-based approach. Moving to a split set of repositories will provide supporting conditions for ultimately disentangling our rather complicated dependency tree.

#### A Mental View

This view is actually the most important one: most coding happens in the mind of the developer and all debugging does. Large, complex software projects are especially susceptible to bit rot and code degradation precisely because one cannot maintain an accurate mental model of the system and all its interconnections.

All of us on the CMR team thus suffer from the tendency to treat the CMR as a black box, excepting the one bit that we are working on at a given time. While a services-based approach can support such thinking, the CMR is still currently a hybrid system where some aspects of it are woven throughout the codebase, disregarding service boundaries.

Even if we were magically able to convert to a 100% services-based approach tomorrow, by having all the code in the same repo, we would most likely eventually introducing accidental close coupling between components. All it would take is a bad day of over-worked developers or core members of the team not being present for a review, etc. Libraries and applications in separate repositories protect against such behaviours and accidents.

Another mental model most CMR developers currently lack is the operational one: how CMR is deployed in production, how the services interact, the types of issues that arise in such a distribute system. MORE TBD.

(notes about the current tendency to treat CMR as a black box, try-it-till-it-works, a hybrid services/library usage approach, not working with CMR as it is deployed in production, no accumulated experiences by most of dev team for running CMR as independent services and troubleshooting of related issues, etc.)

## Splitting the Repos

TBD

## Benefits of Split

TBD

## Difficulties from Split

TBD

## Mitigating Difficulties

TBD