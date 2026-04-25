Goes here.

Points to Build Guides, other resources.

## What is a 'Prompt Neurons Field Technician'?

First off, what *is* a Prompt Neurons field technician?  In the first instance, the term refers to a Managing Member, Employee, or Intern of Prompt Neurons, LLC who will install the H400 `Cloud Chamber` in a business in Kitsap Co., Washington State.  

Otherwise, it means a person designated by one of our geographic-based franchises, to perform a similar function.  *Usually* this means the person will be familiar with the DevSecOps processes, or Software Development and Operations, common in Enterprise or Small or Medium Businesses (SMBs).  However, this is not invariably the case.

We don't really ship the `cloud chamber` boxes *without* having someone install it for you, unless you feel you are up to the task and arrange with us otherwise.  In fact, one of the primary reasons for this *public* repository is to share our internal processes with people who can configure their own hardware, install their own software, and run their own DevSecOps process.  That would be you.

However, in many cases, the person who is going to *use* the box will be non-technical.  They may have a 'field tech' who is in fact a relative -- a brother in law or a nephew or niece who 'takes care of their computer stuff' for them.  That could be you too.

## What is the goal of the Field Technician as regards the `cloud-chamber`

Either you are configuring a device for shipment or field deployment at 'the factory', or else you are preparing hardware -- possibly a 'heterogeneous mix' of hardware -- for deploying to an 'agentic mesh'.  Namely, to the `pion-cloud` which is a tightly related project.

If you are wondering about the physics terms, the Cloud Chamber manifests the Pion Cloud surrounding a nucleon, such as the Nuclear Material in a Neutron Star or created in a laboratory experiment.  There are also Neutron Clouds and Axion Clouds, but these terms are used by other companies and it is too confusing for us to use them too, even if we don't get sued.  So we don't.

## Starting with 'Documentation First' and creating an Azure DevOps environment

The first step in a typical (Amazon is famous for this but it is used elsewhere) Software Development process, is to 'start with the end user documentation'.  In creating Agentic AI, this is still true.  We 'start with documentation' -- often markdown notes in an Obsidian Vault, or just some text pasted as a prompt for a coding agent.  We have tried to gather that text -- specifications, engineering instructions, prompts for this or that coding agent -- in THIS ONE PROJECT.  That is, the installers (`install.md`) files are here.  Instructions for getting your coding agents set up to cooperate are here, and so forth.  

NOTE: adding the `install.md` file collection is part of this feature: https://github.com/promptneurons/cloud-chamber/issues/2

So you have the documentation -- where do you get the Azure DevOps environment?  Well, if you are a Prompt Neurons employee or intern, you are assigned one.  But otherwise you can get a free one using a template process under Azure DevOps below.

## Product Development Engineering Standards

This are mostly for software (product) developers, but for Prompt Neurons, LLC they are here, in the sense that our standards are DELTAs from these:

https://microsoft.github.io/code-with-engineering-playbook/

See also this blog: https://devblogs.microsoft.com/ise

NOTE: Engineering standards baselined Sprint 26042 / at baseline 240849TAPR26

## DevSecOps Engineering Standards

Notice particularly the following comprehensive checklist:

https://microsoft.github.io/code-with-engineering-playbook/engineering-fundamentals-checklist/

Leaving aside the 'Developer' part of the process, which may be entirely handled by your coding agent, or you might just have your own preferred process, IDE, tooling, languages you like, SaaS services you use etc. -- we basically follow a version of this process, which comes with a book from Apress.  It is dotnet-centric and Azure centric, and we modify it for other platforms and languages.

https://dev.azure.com/clearmeasurelabs/Onion-DevOps-Architecture

You will clone an existing Azure DevOps project -- but if you've never used Azure DevOps before (from here on, AzDO or ADO), take some time to explore the above link.

Now for the nitty gritty:  

The code repo is here: https://dev.azure.com/clearmeasurelabs/_git/Onion-DevOps-Architecture

and you will want to download this PDF guide with instructions on 'how to set up a demo'

https://dev.azure.com/clearmeasurelabs/_git/Onion-DevOps-Architecture?path=/.NET%20DevOps%20for%20Azure%20-%20TOC.pdf&version=GBmaster (click the 'Download' link to download the PDF when you get there).

Take careful note of the coloured icons on the left pane.  You are mostly interested in the Git Repository (red), the Pipelines (blue), and with some caveats below the Test Plans (a purple 'lab test tube' icon -- probably not visible yet), and Artifacts (more of a magenta colour).

## Setup of any Prompt Neurons compliant box, including the H400 `cloud-chamber`

https://github.com/promptneurons/cloud-chamber/blob/master/references/extreme-privacy.md (link broken TBD, look here for now: https://inteltechniques.com/links.html )

The most important principle at this point is that everything you need to implement 'a feature' (or correct a bug) starts in the Issue Tracker for the repo, which happens to be here:

https://github.com/promptneurons/cloud-chamber/issues

The feature will be developed there, with all the conversation and context *until* it is prompted, and the prompt should be the last comment at the time the 'feature' is closed in the repo, and moved into 'agentic land' for resolution.  The human-facing feature is closed when there is no more human input.  But this process leaves of handy record of 'what was the human thinking' at that time.

Anyway, this part of the process is under development with this feature: https://github.com/promptneurons/cloud-chamber/issues/21

Getting Started with Security: https://inteltechniques.com/data/10DaySecurity.pdf

## Setup Instructions for a Private Developer Build on Windows 11

https://github.com/promptneurons/cloud-chamber/wiki/Windows-11-Developer-Worstation-Installation-and-configuration

## Setup Instructions for your CI/CD build assuming you have created or have access to an Azure DevOps project

https://github.com/promptneurons/cloud-chamber/wiki/Windows-11-Build-Guide

See also:

https://github.com/promptneurons/cloud-chamber/wiki/MacOS-26.1-(Tahoe)-Build-Guide

https://github.com/promptneurons/cloud-chamber/wiki/Devcontainers-Build-Guide