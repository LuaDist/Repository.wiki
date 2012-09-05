### [under construction]

Luadist requires the presence of [Git](http://git-scm.com) and [CMake](http://cmake.org) on the system. Instructions for installing both of them, depending on your operation system, follow below.

# Linux
Needed packages: `libc-dev`, `gcc`, `g++`, `make`, `cmake`, `git`

Installation:

To install these packages, you can use any system tool (apt-get, aptitude, yum, pacman...), depending on the distribution you use. For example, on Ubuntu Linux you can use: `sudo apt-get install build-essential cmake git`

# OS X
[todo]

# Microsoft Windows

## C and C++ compilers
We will use compilers from [MinGW](http://mingw.org) project.

Installation:

* Download the installer from http://sourceforge.net/projects/mingw/files/latest/download and execute it.
* When the installer offers an option to update the repository catalogues, choose that option:

<center>![Updating the repository catalogues](http://i.imgur.com/zTBdT.png)</center>

* In the _Select Components_ dialog, choose both C and C++ compilers:

<center>![Selecting components to install](http://i.imgur.com/COLMv.png)</center>

After the successful installation, you need to add the path to MinGW to your system `PATH` variable, so that it can be accessed from the command line.

* In the item _System_ of the _Control Panel_. Go to the tab _Advanced_ and open the item _Environment Variables_:

<center>![Selecting components to install](http://i.imgur.com/h7YNI.png)</center>

* In the part _System variables_ locate the variable _Path_ and add a string `;C:\MinGW\bin` at the end. Do not change the preceding values, just add this one to the end and then save the changes:

<center>![Selecting components to install](http://i.imgur.com/apcJ8.png)</center>

## CMake
Installation:

* Download the latest binary installer from http://cmake.org/HTML/Download.html#latest, concretely _Windows (Win32 Installer)_ and execute it.
* When installer offers an option to add CMake to the system `PATH` variable, choose an option to add it _for all users_:

<center>![Adding CMake to the PATH](http://i.imgur.com/hxxuS.png)</center>

## Git
As the git installation, we will use the installer _Git for Windows_ from the project [msysGit](http://msysgit.github.com).

Installation: 

* Download the installer from http://code.google.com/p/msysgit/downloads/list?can=3&q=full+installer+official+git and execute it.
* When the installer offers a selection of components to install, don't change everything, but the _Additional icons_ options:

<center>![Selecting components to install](http://i.imgur.com/rdqgF.png)</center>

* When the installer offers an options to adjusting the `PATH` environment, select the option _Run Git from the Windows Command Prompt_:

<center>![Adjusting the PATH environment](http://i.imgur.com/w0o95.png)</center>
