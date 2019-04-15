:fireworks: Release Notes Team 1.15  :fireworks: 
===


**Stakeholders:** Users, CNCF, Communications team, Release Lead, SIG Release, release notes team

### Purpose of the project

> Release notes give our users a heads-up about what is coming when they install or upgrade to a particular release of Kubernetes.
> They are not primarily for contributors to Kubernetes, who could look at the PRs associated with a particular git tag.
> [Brain Grant Issue #484](https://github.com/kubernetes/community/issues/484)
 

1.14 Release notes can be found [here](https://kubernetes.io/docs/setup/release/notes/)

### [Ideas from 1.14](https://hackmd.io/w3eo7suyQwewR1qr6qEtVQ) :bulb: 
- Labels or prow commands to consider:
    - primary-sig
    - dependency

- Automate collection of major themes in tandem with CNCF blog post
    - addition to relnotes tool or a new tool that collects information based on the k/enhancement number that is associated with the CNCF selected major themes

- Hidden field in a PR that lets you fill in a KEP number :sparkles: 

### Questions that still don't really have definitive answers :question: 
- What is release note "worthy"? (ie. do bug fixes really need to be included? How do we know if a bug fix is significant?)
- What is the best way to organize notes?
- How do most users actually engage with notes?

Proposed Changes for 1.15 :thought_balloon: 
===

### @jeefy's [KEP](https://github.com/kubernetes/enhancements/pull/928 ) for the Changelog site
This will bring several changes:
    - 