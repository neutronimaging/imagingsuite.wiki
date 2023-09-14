To build the libraries and applications of the ImagingSuite, you will need:
* A C++ compiler that can compile C++17 code
* Qt 6.2.x and newer. [Download Qt](https://www.qt.io/download-qt-for-application-development) there is a free community version of the _Qt Online installer_. The Qt installation includes the IDE Qt Creator.<br />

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
### Install using MacPorts
The former way, now deprecated
```bash
sudo port install libxml2
sudo port install tiff
sudo port install cfitsio
sudo port install fftw-3-single
sudo port install armadillo
sudo port install pybind11
```

The fftw-3-single library installs fftw3 as dependency 

### Install NeXus
NeXus can be tricky to get running on MacOS. The best way seems to be to compile locally and install on the default path.
```bash
mkdir build
cd build
cmake ../code-4.4.2 -DENABLE_HDF5=1 -DENABLE_CXX=1  -DCMAKE_BUILD_TYPE=Release  
cmake --build . --target install
```

Install tries to copy the files to ```/usr/local``` in the subfolders lib, share, and include.


## Linux

### Ubuntu 20.04 LTS
The Linux installation requires that you install the development tools with the package manager of the distribution. Qt may be downloaded from their website to get the latest version.

* Install g++ compiler (sudo apt-get install build-essential)
* Install git, cmake, ninja
* Download and install the Qt environment, the one in the distribution may be too old.
* Install ```sudo apt-get install libcfitsio-dev libtiff-dev libxml2-dev libnexus1 libnexus-dev libfftw3-dev libarmadillo9 libarmadillo-dev``` and dependencies
* Install ```sudo apt-get install cmake libx11-dev xorg-dev libglu1-mesa-dev freeglut3-dev libglew1.5 libglew1.5-dev libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev libglfw3-dev libglfw3```

### Ubuntu 22.04 LTS
The Linux installation requires you to install the development tools with the distribution package manager. Qt may be downloaded from their website to get the latest version.

* Install g++ compiler (```sudo apt-get install build-essential```)
* Install git, CMake, and ninja ```sudo apt-get install cmake git ninja-build```
* Download and install the Qt environment; the one provided by the distribution may be too old.
* Install ```sudo apt-get install -y libcfitsio-dev libtiff-dev libxml2-dev libnexus1 libnexus-dev libfftw3-dev libarmadillo10 libarmadillo-dev pybind11-dev``` and dependencies
* Install ```sudo apt-get install -y libx11-dev xorg-dev libglu1-mesa-dev freeglut3-dev libglew2.2 libglew-dev libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev libglfw3-dev libglfw3 libxkbcommon-dev```


### CentOS 8.x
1. Install essentially everything needed for compilation: sudo yum -y groups install "Development Tools"
2. Install scientific support: sudo yum -y groups install “Scientific support"
3. Install following using sudo yum install
    1. Fftw3-devel
    2. Cfitsio + cfitsio-devel
        1. Download latest epel-release rpm from http://download-ib01.fedoraproject.org/pub/epel/7/x86_64/ or https://centos.pkgs.org/8/epel-x86_64/cfitsio-devel-3.47-1.el8.x86_64.rpm.html
        2. Install epel-release rpm: sudo rpm -Uvh epel-release*rpm
        3. Install cfitsio rpm package: sudo yum install cfitsio cfitsio-devel
        4. CentOS and Ubuntu stores the fits headers on different locations. This has to be handled in the QMake .pro files.
            1. Determine which distro using the file /etc/os-release
            2. Add include path if distro is CentOS
    1. ```sudo yum install libtiff-devel libxml2-devel```
    3. Libnexus0-devel
        1. ```sudo dnf --enablerepo=powertools install libaec-devel``` 
        2. Install dependencies: ```sudo yum install hdf hdf-devel hdf5 hdf5-devel mxml mxml-devel```
        2. ```yum-config-manager --add-repo https://yum.isis.rl.ac.uk/rhel/7/x86_64```  (https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/deployment_guide/sec-managing_yum_repositories)
        3. 
    4. Install armadillo ```dnf --enablerepo=powertools install armadillo-devel``` 
    5. Install Qt
        1. Install mesaGL: sudo yum install mesa-libGL-devel
        2. Install Qt6.2.x  ( Old: sudo yum install qt5-qtbase qt5-qtbase-devel qt-creator)
4. Set environment variables in ~/.bashrc (_need update_)
    1. export WORKSPACE=/home/"your account"/git
    2. export QTBINPATH=/usr/lib64/qt5/bin/ (this is the default CentOS location for Qt)

## Windows
