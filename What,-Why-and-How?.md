Welcome to the opinionated-kubernetes wiki!

## Description
This repository intends to aggregate the best trends, practices, and tools for creating, managing, and monitoring Kubernetes clusters. As the name suggests this repository is opinionated which may come at the cost of some flexibility and may not fit all the use cases. The original target audience of this repository is teams that manage < 5000 services and < 1000 nodes. Another primary goal of this repository would be to provide detailed educational material around software components selected to be used within the repository.

## What are we trying to achieve?
Kubernetes is based on a microkernel architecture, which has allowed easy addition, update, and removal of addons onto the cluster. This marvelous design has also posed some challenges, where multiple addons do very similar jobs. It can take a lot of dev efforts to create a cohesive and coherent Kubernetes cluster in production, given the vast amount of open-source and proprietary solutions available. Teams can often develop in-house solutions that strive to solve similar problems as the cluster grows larger. We strive to provide an opinionated set of software and tooling with Kubernetes that is sufficient to run a production-ready Kubernetes cluster.

## Why was this required?
There are various techs out there that will help someone get started on Kubernetes, but when it comes to creating a production-ready infrastructure, resources and know-how is often hidden behind proprietary walls. Reusable and ready-to-deploy tooling can save teams time so that they can innovate for security, resiliency, and scalability features.

## How is the selection made? How is the cohesiveness of various software components maintained?
1. Maximum utilization of exiting Kubernetes features available from CNCF.
2. Software selection is biased towards adoption rate, simplicity, community support, and cost efficiency (in that order).
3. Only a minimal set of software that reaches its intended goal should exist in the repository.
4. Replacement of similar software by another one should be accompanied by tools and guidelines on migration.
5. Use of declarative paradigm/ IAC instead of imperative command executions wherever possible.



