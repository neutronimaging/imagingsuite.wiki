To build the libraries and applications of the ImagingSuite, you will need:
* A C++ compiler that can compile C++17 code
* Qt 6.2.x and newer with at minimum the Qtchars module, we recommend the LTE version 6.5.3, . [Download Qt](https://www.qt.io/download-qt-for-application-development) there is a free community version of the _Qt Online installer_. The Qt installation includes the IDE Qt Creator.
   - For the build to know where Qt is installed, it is required to set an environment variable "QTPATH" to the platform folder of the Qt installation, for example, using the bash command `export QTPATH="C:\Qt\6.5.3\msvc2918_64"`
* A python of version 3.6 or higher, we recommend setting this using a Conda environment.
* The C++ package manager Conan, version 2.0 or higher, which can be installed by pip  <br />
* Newest version of cmake, which can be installed by pip

Each operating system has its own compiler and may require extra tools and we will describe how to install them below.

## MacOS
The main component needed to build the imagingsuite is the clang compiler distributed via Xcode (command line tools). It can be downloaded on [Xcode](https://developer.apple.com/download/) or on AppStore.

For MacOS with arm CPU's, such as M1 or M2, the CPU instruction translation toolset sse2neon is required. It is installed via homebrew:

```bash
brew install sse2neon
```

## Linux

### Ubuntu 24.04 LTS
The Linux installation requires you to install the development tools with the distribution package manager. Qt may be downloaded from their website to get a newer version than the one coming with the distro.

* Install g++ compiler (```sudo apt-get install build-essential```)
* Install ```sudo apt-get install -y xorg-dev libglu1-mesa-dev freeglut3-dev libglew2.2 libglew-dev libglu1-mesa libglu1-mesa-dev libgl1 libglx-mesa0 libgl1-mesa-dev libglfw3-dev libglfw3 libxkbcommon-dev patchelf```
### Install Qt via command line (optional)
* Run: ```sudo apt-get install -y python3-pip```

Install aqt
```bash
pip3 install aqt
```

* With aqt installed, run:
```
aqt list-qt linux desktop
``` 
to list Qt versions for Linux

* Example (installing Qt version 6.5.3 for x86-64 architecture):
```
cd ~
aqt install-qt linux desktop 6.5.3 gcc_64 
```

This will install Qt in `~/Qt`


## Windows
Install Visual Studio 2022 for the c++ compiler version 17
