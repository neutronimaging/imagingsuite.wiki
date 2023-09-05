Building imagingsuite requires the following steps
# Prerequisites
Make sure that you have installed [all need tools and environments](https://github.com/neutronimaging/imagingsuite/wiki/Prerequisites-for-building)

# Clone repositories
Navigate to the root folder for your local repositories and clone the following repositories from https://github.com/neutronimaging :
## Imagingsuite
This is the main repository for core and algorithm libraries as well as applications like MuhRec. 
```bash
git clone https://github.com/neutronimaging/imagingsuite.git
```

__Note__ MuhRec and the tomography framework are planned to be moved to the muhrec repository.

## ExternalDependencies
The ExternalDependiences repository contains headers and binaries from libraries that are needed to compile the imagingsuite
```bash
git clone https://github.com/neutronimaging/ExternalDependencies.git
```
## scripts
The python bindings are deployed including the following collection of scripts. 
```bash
git clone https://github.com/neutronimaging/scripts.git
```
This repository provides useful functions for reading data and some processing.

## TestData
The TestData repository is a collection of data used by unit tests
```bash
git clone https://github.com/neutronimaging/TestData.git
```

# Platform specific build instructions
* [Build instructions for Windows](https://github.com/neutronimaging/imagingsuite/wiki/Build-instructions-Windows)
* [Build instructions for MacOS](https://github.com/neutronimaging/imagingsuite/wiki/Build-instructions-MacOS)
* [Build instructions for Liunx](https://github.com/neutronimaging/imagingsuite/wiki/Build-instructions-Linux)