Instructions for windows devstation go here.

1. Start with the _Extreme Privacy_ guide for Windows (Official Field Tech's will have access to the book): https://inteltechniques.com/links.html

2. In actual practice, we have numerous variances from the baseline documentation above.

Baseline testing is noted in PN ticketing systems as either a DTG (right now 242237TAPR26 for this baseline ;) ) or else as a MANTIS number, which refers to the ticketing system that contains a work order for an actual installation or test, when conducted by a human.  Our current release of MacOS 26.1 is at baseline MANTIS-69.  The Windows 11 installation has *not* yet been baselined or tested, and thus does not have a MANTIS baseline ticket yet.

This stage of 'normalizing' across operating systems, 'distros', and packaging systems, uses our portability library called Yurt.  This is a very small set of scripts that center around an 'environment' directory located by the variable `YURT_ENV_DIR`.  The scripts are bash for most installations, including on Windows WSL, or even MSYS2, but for stock Windows 11 there are `windows powershell` equivalents.  Not that `windows powershell` and `powershell` are (confusingly) two *different* Microsoft products.  Windows Powershell is not the same as the powershell programme used in Azure Cloud Shell, as an example.  Powershell *without* the Windows bit potentially runs in bash, as `pwsh`.  

## The PN Yurt Portability Library

Our Yurt portability scripts actually target an even earlier 'bootstrap' stage, similar to using `busybox` in a linux distro.  That is, it targets a _minimal_ portable shell, similar to `ash` in busybox, and certainly including `zsh` (MacOS) and `bash` (GNU/Linux) as targets.  Further, it does *not* assume either perl or python are present, even though these are often 'build essential'.  Rather, it targets gawk and gsed (and thus, grep), as well as the 'ed' editor.

We will assume, however, that you are not targeting MinGW or MSYS2 (or the rather older Cygwin) and get on with the Windows Powershell installation.

## Chocolatey/Boxstarter method

There are, basically, two approaches -- start with `chocolatey` package system and add the `boxstarter` (windows) powershell scripts, or start by installing pn-desktop first.  The former is for developers, but you (Field Tech) are a developer and that's why you are on this page:

TODO: Steps for chocolatey/boxstarter bootstrap.





