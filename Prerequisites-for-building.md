To build the libraries and applications of the ImagingSuite, you will need:
* A C++ compiler that can compile C++11 code
* Qt 5.9 and newer. [Download Qt](https://www.qt.io/download-qt-for-application-development) there is a free community version. The Qt installation includes the IDE Qt Creator.<br />

Each operating system has its own set of tools and we will describe how to install them below.

## MacOS
The main component needed to build the imagingsuite is the compiler Xcode (command line tools). It can be downloaded on [Xcode](https://developer.apple.com/download/) or on AppStore.

There are also some gnu libraries needed. They are best obtained through [MacPorts](https://www.macports.org/) that needs to be installed.

   sudo port install libxml2<br/>
   sudo port install tiff <br/>
   sudo port install cfitsio<br/>
   sudo port install fftw-3-single<br/>

The last library installs fftw3 as dependency 

## Linux
The Linux installation requires that you install the development tools with the package manager of the distribution. Qt may be downloaded from their web site to get the latest version.

* Install g++ compiler  
* Download and install the Qt environment, the one is in the distribution may be too old.
* Install libcfitsio-dev, libtiff-dev, libxml2-dev, libnexus0-dev,libfftw3-dev and dependencies

## Windows