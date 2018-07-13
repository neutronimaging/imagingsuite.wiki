# Introduction
The release of a new official version of an application includes the following steps. 

# Packaging
Use the build, deploy, and packaging scripts scripts for the application you want to deploy. Build scripts are located in the folder imagingsuite/build that contains build scripts for MacOS, Windows, and Ubuntu Linux.
A typical process to package MuhRec on Mac would be:
`
imagingsuite/build_all.sh
imagingsuite/applications/muhrec/deploymuhrec_mac.sh
imagingsuite/applications/muhrec/package_mac.sh
`
Which would create the artefact muhrec_YYYYMMDD.dmg

# Package testing

# Release note

# Uploading

# Prepare DOI

# Notify the user community