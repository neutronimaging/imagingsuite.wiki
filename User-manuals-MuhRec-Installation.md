# Installing MuhRec
There is currently no installer that helps you so it requires a few manual steps to get running.

* Download the latest binaries (the date is part of the file name) for your OS [here](https://github.com/neutronimaging/imagingsuite/releases)
* Unpack the file
* Copy (and rename) it to the location of your preference.
* Locate the executable

## Installing on Windows
    * <b>Windows</b> \<Muhrec folder\>/muhrec.exe <br />There may be some problems starting under windows:

	*  If you get the error message that MSVCR110.DLL is missing. It indicates that you did not previously install the VC redistributable for Visual C++ 2012. Please download the 64-bit version of [Microsoft Visual C++ 2012 Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=30679) from Microsoft and install.
	*  If you get the error message that MSVCR120.DLL is missing. It indicates that you did not previously install the VC redistributable for Visual C++ 2013. Please download the 64-bit version of 
[Microsoft Visual C++ 2013 Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=40784) from Microsoft and install (unfortunately there is no direct link).
	* If you get the error message that VCOMP140.DLL is missing. It indicates that you did not previously install the VC redistributable for Visual C++ 2015. Please download the 64-bit version of [Microsoft Visual C++ 2015 Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=53587) from Microsoft and install.

## Installing on MacOS
The muhrec.app is the executable. You can place it in the ```/Applications``` folder for system wide access.

## Installing on Ubuntu
    * <b>Linux</b> \<Muhrec folder\>/muhrec is a script setting environment variables and call the application. 

# Starting problems
There could be new parameters added to the configuration of each release, therefore it is recommended to start with a new project (file => new) when you update.

If start-up problems persist you have to take the long trip:
    * Delete the file CurrentRecon.xml from the folder \<home path\>/.imagingtools+
    * Start muhrec
    * Delete all processing modules and add them again. Browse for the dynamic library with preprocessing modules (mostly stdpreprocmodules etc., don't take the file with GUI in the filename)
    * Press configure on the back projector and browse for the file stdbackproj.
    * Select a back projector from the list.
    * This should do the trick.