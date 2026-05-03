Welcome to the cloud-chamber wiki!

If you are here, it is probably because you are a developer, so you know what github is, and are looking for information about Prompt Neurons repositories, and specifically the 'Prompt Neurons H400 Retail Box' which is code-named 'Cloud Chamber'.  Welcome.  This is the primary human readable documentation.  Our various repos and other documentation should all be linked here

You can find out about our

- Engineering Standards and Software
- [Product Catalog](https://github.com/promptneurons/cloud-chamber/wiki/Product-Catalog) and Product Roadmaps
- Guides for Getting Started[1], Finding Tutorials, and links to relevant resources on the Web
- A collection of playbooks for Field Techs on how to prepare and configure the platforms we support or are intending to support

and of course file issues or PRs.

[1]: Definitely start here with the [README.md file](https://github.com/promptneurons/cloud-chamber) for `cloud-chamber` for a platform overview, at the single physical box level. 

The main reason for `cloud-chamber` is to configure the Prompt Neurons H400 'Retail Box'.  Why do you need such a thing if you are a developer?  Essentially, you need the `Cloud Chamber` retail box because if you use large repositories of open source software, such as Maven Central or NPMjs registry, you really need someplace to do artifact management, such as with Nexus or JFrog's Artifactory.  If you don't, you risk not being able to do a local software build, in the event of a 'net outage'.  

We don't ship these products yet, and if you are a developer you can figure out how to install a self-hosted free tier version for your own use.  None the less, you will likely want a 'server' somewhere on your 'home' network, with plenty of disk space, and you also need some place to put local models or set up ollama or whatever as well.  By the time you are done, it really is handy to have the equivalent of a 'Linux distro' and a packaging system to install and configure and register the packages.  And, well, here we are.

## Devstation

The first thing you would probably like to do is set up a Developer Workstation ('devstation'), for yourself, before you get to all the other things you want to be doing instead.  We know the feel.

- [DevStation Build Guides](target page)

## Disk Layout and Standard Locations

XDG .local and .config
where that is on windows

Disk layout - where are c:\Projects c:\Build,  AzDO Build Agent install, ProgramData for choco/boxstarter, installed Powershell modules from Brandon Olin process, Pester to go?
(this work dates from April 2021 to September 2022)

Note location AppData/Local/

show how

'devstation' builds - list platforms supported in `cloud-chamber` wiki
1. look at .pdf and document how to make a demo AzDO
2. set one up for KL linked to johngoodwin@kitsaplabs 
3. show ISE for devcontainers
4. use scripts and CI/CD and on prem build agents and document setup
5. including build guides for supported platforms that start with Extreme Privacy
6. practice yeoman + rush stack + boxstarter/chocolatey yurt 

## List location of engineering standards

## Useful resources for Field Techs

Influencers to follow: [simonwillison](https://simonwillison.net/), [gwern](https://gwern.net/scaling-hypothesis) etc - full list needed

https://devblogs.microsoft.com/ise

https://microsoft.github.io/code-with-engineering-playbook/

https://spack-tutorial.readthedocs.io/en/latest/tutorial_basics.html

https://mu2ewiki.fnal.gov/wiki/Building_Offline_with_cmake https://mu2e.fnal.gov/

https://github.com/Mu2e/Tutorial

https://mu2ewiki.fnal.gov/wiki/Spack

## Specific Platforms

Installation of java, npm/nodejs/nvm, uv and miniconda3 for python
relation to Nexus on Mini Mac.

> This section lists documentation (.md files) within the `cloud-chamber` repo.

### Platforms

#### MacOS 26.1

https://github.com/promptneurons/cloud-chamber/blob/master/config/platforms/macos-26.1.yaml

https://github.com/promptneurons/cloud-chamber/blob/master/config/packages/macos-core.md

https://github.com/promptneurons/cloud-chamber/blob/master/config/packages/macos-dev.md

#### Windows 11

Note: Windows 11 is expected to be developer quality, so able to support Hyper-V, Docker Desktop, WSL, etc.  However the `pn-desktop` software [2] (which is just an ElectronJS application) can run on pretty much any reasonable and recent Windows system.

[2]: https://github.com/promptneurons/cloud-chamber/issues/31

Configuration: https://github.com/promptneurons/cloud-chamber/blob/master/config/platforms/windows-11.yaml

### Packages

Configuration: 

- https://github.com/promptneurons/cloud-chamber/blob/master/config/packages/java.md

- https://github.com/promptneurons/cloud-chamber/blob/master/config/packages/nodejs.md

## Authentication and Access

describe Authentik SSO configuration and setup

## Page Status

TODO: https://github.com/promptneurons/cloud-chamber/issues/33