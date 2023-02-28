# Prerequisites 
Install the build environment and libraries described on 
## MacOS and Linux
Set the environment variables on MacOS and Linux
- WORKSPACE to the location of your git root folder e.g. ~/git
- QTBINPATH to the bin folder of your Qt installation

This variable will be used by build and deployment scripts to find build tools for the used Qt distribution. By using this variable there is no need to locally modify the build scripts.

### Linux dependencies
To build on linux, you need the following packages (ubuntu names):
- libcfitsio-dev
- libtiff-dev
- libxml2-dev
- libnexus-dev
- libfftw3-dev
- libarmadillo-dev
- libarmadillo9

## Windows
Set the user environment variables 
- WORKSPACE to the location of your git root folder e.g. \%USERPROFILE\%\\git 
- QTBINPATH to the bin folder of your Qt installation e.g. C:\Qt\5.9\msvc2015_64\bin. It is important to select the compiler version you intend to use when you compile the suite.
- MSVCVARPATH to the folder containing the vcvarsall.bat for the compiler you want to use. This can vary a lot depending on the compiler version you are using.

Note: The environment variables are configured in the system setting. The easiest way to find the dialog is to use system search and ask for "environment variables". 


# Build in Qt Creator
Building in Qt Creator is best done by creating a session including the required projects. Typically, the following projects are needed:
* Core libraries: kipl, moduleconfig, and readerconfig
* ImagingAlgorithms
* Framework libraries
* GUI: At least QtAddons but most likely also QModuleConfigurator
* The application(s)

# Build with scripts
The build scripts in the folder imagingsuite/builds are set up to build all projects from scratch. You can use it directly after cloning the repository. You can either call each build script individually or the build_all.sh which builds all projects at once. Build all has the advantage that the component are built in the correct order. The build takes about 5 minutes to complete, this may vary depending on your computer.

```bash
cmake ..\imagingsuite\ -G="Visual Studio 16 2019" -DCMAKE_PREFIX_PATH=C:\Qt\6.2.2\msvc2019_64\lib\cmake\ -DCMAKE_INSTALL_PREFIX="../install/" 
cmake --build . --config Release
```
## Build on Ubuntu
```~/Qt/Tools/CMake/bin/cmake ../imagingsuite/ -DCMAKE_INSTALL_PREFIX=../install -DPYTHON_LIBRARY=/home/kaestner/anaconda3/lib/libpython3.9.so -DPYTHON_INCLUDE_DIR=/home/kaestner/anaconda3/include/python3.9m -DPYTHON_EXECUTABLE=/home/kaestner/anaconda3/bin/python -DCMAKE_PREFIX_PATH=~/Qt/6.2.4/gcc_64 -G="Ninja"```


## Build with conan

```bash
mkdir build-imagingsuite
cd build-imagingsuite

conan install ..\imagingsuite\ --profile ..\imagingsuite\profiles\windows_msvc_16_release
activate.bat
C:\Qt\Tools\CMake_64\bin\cmake.exe ..\imagingsuite\ -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=C:\Qt\6.2.2\msvc2019_64\lib\cmake\ -DCMAKE_INSTALL_PREFIX="../install/"
C:\Qt\Tools\CMake_64\bin\cmake.exe --build . --config Release --target install

deactivate.bat
```


# Deployment 
Locate the deployment scripts for each application in the applications folder. The script will bundle prepare the binaries for distribution. 
## Locations of the deployment scripts
* Muhrec `imagingsuite/deploy/`
    * Windows - /win/deploymuhrec_win.bat
    * MacOS - /mac/deploy_muhrec_mac_debug.sh
    * Linux - /linux/deploymuhrec_ubuntu_withQT.sh
* KipTool `imagingsuite/deploy/`
    * Windows - /win/deploykiptool_win.bat
    * MacOS - /mac/deploy_kiptool_mac.sh
    * Linux - /linux/deploykiptool_ubuntu_withQT.sh