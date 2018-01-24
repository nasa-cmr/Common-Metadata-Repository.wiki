## Introduction

The CMR is both an award-winning system used by a global community as well as a complex, aging, and sometimes fragile distributed system embodying a history of different and sometimes conflicting development and deployment goals. Over the course of the past year we have taken the time to observe our team's development process and have attempted to identify the higher-level - sometimes perceptual - blockers for us a developers in being able to quickly and consistently release quality features to the CMR. Sometimes this has taken the form of conversations and PRs, and at other times writing experimental features for the CMR or using the CMR libraries and apps in third-party tools. All of these explorations have been instrumental in building a larger picture of our development practices and some of the hidden obstacles to an improved developer -- and ultimately user -- experience.

## Problem

The biggest problem we have identified in the CMR is a tight coupling of CMR components to each other via code dependencies (where CMR-specific libraries and apps are dependencies in other CMR libraries and apps, sometimes cyclically so). This has been identified as a significant contributing factor to the following:

* The stalled out move of the CMR from a partial services-based approach to a fully services-based approach
* The difficulty in setting up and running a local, services-based deployment of CMR by developers that is easy to use for testing and the development of new features
* The lack of experience in running CMR in a distributed manner by developers (with the exception of one of us who is the AWS deployment expert), and thus lack of exposure to the array of issues that face a distributed deployment of CMR and the ability proactively code for an improved CMR deployment
* Long development times of new features (e.g., concepts) where non-service dependencies are scattered across multiple CMR libraries and applications (note, however, this is not the sole issue preventing rapid feature implementation)
* The continued presence of unused, out-dated CMR-specific libraries and applications

## Recommended Solutions

The following works would address all of these. The are intended to be a representation of a solution set, not the final or only possible solutions:

* Improve the developer, CI/CD, and deployment tooling for CMR - see [[Preparatory Work for Split]]
* Split the monolithic repository into a group of repositories - see [[Repository Split Rational]]
* Create a new development environment that runs more closely to how CMR runs in production - see [Prototype a new approach for a CMR development environment manager](https://github.com/cmr-exchange/dev-env-manager/issues/1)
* Finish migrating CMR to a fully services-based implementation
* Remove out-dated CMR services, libraries, and plugins
* Replace one-off apps or services with more commonly used AWS services or open source tools that do the same thing