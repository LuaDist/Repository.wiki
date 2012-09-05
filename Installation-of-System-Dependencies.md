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

1. Download the installer from http://sourceforge.net/projects/mingw/files/latest/download and execute it.
2. When the installer offers an option to update the repository catalogues, choose that option.
3. In the _Select Components_ dialog, choose both C and C++ compilers.

After successful installation, you need to add the path to MinGW to your system `PATH` variable, so that it can be accessed from the command line. This you can do in the option _System_ in the _Control Panel_. Go to the tab _Advanced_ and open the item _Environment Variables_. In the part _System variables_ locate the variable `PATH` and add a string `;C:\MinGW\bin` at the end. Do not change the preceding values, just add this one to the end! Then save the changes.

## CMake
Installation:

1. Download the latest binary installer from http://cmake.org/HTML/Download.html#latest, concretely _Windows (Win32 Installer)_ and execute it.
2. When installer offers an option to add CMake to the system `PATH` variable, choose that option.

## Git
As the git installation, we will use the installer _Git for Windows_ from the project [msysGit](http://msysgit.github.com).

Installation: 

1. Download the installer from http://code.google.com/p/msysgit/downloads/list?can=3&q=full+installer+official+git and execute it.
2. When the installer offers a selection of components to install, don't change everything, but the _Additional icons_ options.
3. When the installer offers an options to adjusting the `PATH` environment, select the option _Run Git from the Windows Command Prompt_.