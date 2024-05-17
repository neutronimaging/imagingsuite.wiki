Building imagingsuite requires the following steps
# Prerequisites
Make sure that you have installed all the needed tools for building with your particular platform and have set the QTPATH environment variable (https://github.com/neutronimaging/imagingsuite/wiki/Prerequisites-for-building)

# Clone repository
Navigate to the root folder for your local repositories and clone the following repositories from https://github.com/neutronimaging :
## Imagingsuite
This is the main repository for core and algorithm libraries as well as applications like MuhRec. 
```bash
git clone https://github.com/neutronimaging/imagingsuite.git
```

__Note__ MuhRec and the tomography framework are planned to be moved to the muhrec repository.

## TestData
The TestData repository is a collection of data used by unit tests. This repository is only needed if you want to run the unit tests.
```bash
git clone https://github.com/neutronimaging/TestData.git
```

# Build instructions
Ensure that you are using your conda environment with the correct version of Python, Conan and CMake, if you opted to use conda environment for building (recommended). Navigate to the imagingsuite root folder and run conan with the profile corresponding to your platform. Profiles for Windows with Visual Studio 2022, Linux with gcc 11, MacOS Big Sur with clang 13 and x64 arch and MacOS Sonoma with clang 15 and ARM arch are provided with the repository.

## Run conan
Conan is run in the the root of the imagingsuite repository.

### On Windows
For configurations not mentioned here, a new profile will need to be created manually. The correct profile is chosen when running the conan command as shown below for Windows:
```bash
conan install . --profile:host profiles\windows_msvc_17_release --profile:build profiles\windows_msvc_17_release --build=missing
```

### On MacOS
```bash
conan install . --profile:host profiles/macos_arm_clang_15_release --profile:build profiles/macos_arm_clang_15_release --build=missing
```

### On Ubuntu
```bash
conan install . --profile:host profiles/linux_gcc_11_release --profile:build profiles/linux_gcc_11_release --build=missing
```

## Prepare CMake 
Once Conan has installed all your dependencies, create a build folder and enter it
```bash
mkdir <path to location>/build-imagingsuite
cd <path to location>/build-imagingsuite
```
navigate to the newly created "build-imagingsuite" folder located at "../build-imagingsuite" and run cmake to configure the build:
```bash
cmake ../imagingsuite/ -DCMAKE_PREFIX_PATH=%QTPATH%/lib/cmake/
```
If multiple c++ and c compilers are present on your system, it might be necessary to specifically specify them using the `-DCMAKE_CXX_COMPILER` and `-DCMAKE_C_COMPILER` flags.
Then build the applications using cmake. The --config flag is necessary for multi-config compilers such as visual studio:
```bash
cmake --build . --config Release
```

## Deployment
### Windows
Following the build, the applications needs to be "deployed" by Qt to have the correct Qt dependencies (Not needed for Linux).
To deploy the applications, navigate to the folder they have been built in (`cd applications/Release` for Windows and `cd Release` for MacOS) and run the corresponding Qtdeploy scripts:
```bash
${QTPATH}/bin/windeployqt muhrec.exe
${QTPATH}/bin/windeployqt imageviewer.exe
```

### MacOS
Exchange "windeployqt" with "macdeployqt" for MacOS.
```bash
${QTPATH}/bin/windeployqt Release/MuhRec.app
${QTPATH}/bin/windeployqt Release/ImageViewer.app
```
The apps must also be signed
```
codesign --force --deep --sign - Release/MuhRec.app
codesign --force --deep --sign - Release/ImageViewer.app
```

### Linux
On Linux the runpaths of the shared libraries needs to be amended to point to their current directory. This is most easily done with patchelf. Navigate to the lib directory: build-imagingsuite/Release/lib and run the following command:
```bash
patchelf --set-rpath '$ORIGIN' *.so*
```

## Testing
If you want to run the test suite, it can now be done from the root build folder with the ctest command:
```bash
ctest --build-config Release
```
Testing requires that you ran the deployment in the Applications/Release folder.

## Bundle
Finally you can bundle the built application into a distributable zip folder:
Windows (in the parent directoryof build-imagingsuite)
```bash
7z a Windows-MuhRec.zip "build-imagingsuite/applications/Release/*" -xr!t*.exe -xr!muhreccli.exe -xr!verticalslicer.exe "build-imagingsuite/lib/Release/*.cp*" #-xr!Testing
```
Linux (in the build-imagingsuite/Release directory)
```bash
zip -r ../../Ubuntu-MuhRec.zip * -x "applications/t*" -x "applications/verticalslicer" -x "generators*"
```
MacOS (in the build-imagingsuite/Release directory)
```bash
zip -r ../../MacOS-arch-MuhRec.zip * -x "t*" -x "verticalslicer" -x "generators*" -x "lib/*.dylib" -x "lib/*.h"
```