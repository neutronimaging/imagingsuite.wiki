# Prerequisites 
To build the libraries and applications of the ImagingSuite, you will need:
* A C++ compiler that can compile C++17 code
* Qt 6.2.x and newer. [Download Qt](https://www.qt.io/download-qt-for-application-development) there is a free community version. The Qt installation includes the IDE Qt Creator.<br />

Each operating system has its own set of tools and we will describe how to install them below.

## MacOS
The main component needed to build the imagingsuite is the compiler Xcode (command line tools). It can be downloaded on [Xcode](https://developer.apple.com/download/) or on AppStore.

There are also some gnu libraries needed. They are best obtained through [MacPorts](https://www.macports.org/) that needs to be installed.

### Install using HomeBrew
The new way, recommended
```bash
brew install cmake
brew install armadillo
brew install FFTW
brew install pybind11
brew install cfitsio
```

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
