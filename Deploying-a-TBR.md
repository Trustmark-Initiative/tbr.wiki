> This page is part of the [TBR User Guide](https://github.com/Trustmark-Initiative/tbr/wiki).

> **NOTE**: The TBR is not yet ready for operational use. We expect to release TBR 1.0 for operational use in early 2021.

***

The [_Trustmark Binding Registry_ (TBR)](https://github.com/Trustmark-Initiative/tbr) is an open source software tool that can be used to  publish "bindings" between trustmarks and the endpoints that information sharing systems use to communicate with other systems. Typically, these system endpoints are represented using metadata objects called "endpoint descriptors" or similar terminology. You can deploy an instance of the TBR at a public-facing location, so that stakeholders in your community can view and use the bindings that you have published. You can also deploy a TBR for personal, non-public use on a workstation or laptop.

There are two basic ways to deploy the TBR software.

### Deploying a TBR the Hard Way from Source Code

You can deploy a TBR instance directly from the [TBR source code](https://github.com/Trustmark-Initiative/tbr), but this option requires expertise in setting up a Java runtime environment, deploying a web server, and configuring a back-end database. In other words, it can be done, but it is not easy. We do not provide instructions for this option, since there is no "best" way to do it, and we assume that anybody who chooses this option has enough system administration skills to figure out the details and tailor their deployment to their preferences and needs.

### Deploying a TBR the Easy Way Using Docker

A much easier option is to deploy a TBR using the [Trustmark Tools Deployer](https://github.com/Trustmark-Initiative/trustmark-tools-deploy). It enables you to deploy a TBR in just a few steps, using the [Docker](https://www.docker.com/) virtualization platform. We believe this is the best option for most TBR users. This option is suitable for all deployment use cases, from deployment of a public-facing TBR by a system administrator in a data center to setting up a private, one-person TBR on your laptop. Please see the [Trustmark Tools Deployer Tutorial](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki) for more information about this option.

***

Previous: [Trustmark Framework Background and Basic Concepts](Trustmark-Framework-Background-and-Basic-Concepts)