# Prerequisites 
Set the environment variables on MacOS. This best done in the file ```~/.zshrc```: 
- WORKSPACE to the location of your git root folder e.g. ~/git
- QTBINPATH to the bin folder of your Qt installation

This variable will be used by build and deployment scripts to find build tools for the used Qt distribution. By using this variable there is no need to locally modify the build scripts.

# Installing dependencies
## Packet manager
The imaging suite is based on a collection of dependencies. These are best installed using [Homebrew](https://brew.sh/). 


# Building

# Deployment 
The cmake-build creates the binaries for the application and their supporting libraries, but they can't be used as built. First you have to run a deployment script that copies additional dependencies and creates the correct paths for each lib and application. 
The muhrec deployment script is located in ```<repos workspace>/imagingsuite/mac/deploy_imageviewer_mac_arm64.sh```. This script senses the CPU-type on the current system and copies the needed files.

The deployed obtains a dummy-signature using code sign. This makes it possible to run the application on any mac.

The deployment script copies the complete app bundle to the folder ```<repos workspace>/deployed``` as app bundles and also as .dmg file for distribution. 
