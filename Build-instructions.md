# Prerequisites 
Install the build environment and libraries described on 
Set the environment variable QT_PATH on MacOS and Linux. This variable will be used by build and deployment scripts to find build tools for the used Qt distribution. By using this variable there is no need to locally modify the build scripts.

# Build in Qt Creator
Building in Qt Creator is best done by creating a session including the required projects. Typically, the following projects are needed:
* Core libraries: kipl and moduleconfig
* ImagingAlgorithms
* Framework libraries
* GUI: At least QtAddons but most likely also QModuleConfigurator
* The application(s)

# Build with scripts
The build scripts in the folder imagingsuite/builds are set up to build all projects from scratch. You can use it directly after cloning the repository. You can either call each build script individually or the build_all.sh which builds all projects at once. Build all takes about 5 minutes to complete.

# Deployment 
Locate the deployment scripts for each application in the applications folder. The script will bundle prepare the binaries for distribution. 