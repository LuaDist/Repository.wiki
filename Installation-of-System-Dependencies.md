### [under construction]

Luadist requires the presence of C compiler, [Git](http://git-scm.com) (any recent version) and [CMake](http://cmake.org) (at least of version 2.8.4) on the system. For installation of some modules distributed by Luadist, C++ compiler can also be required.
For installation instructions depending on your operation system, see below.

# Linux (and other Unixes)
On most Linux systems, _C_ and _C++_ compilers, _make_, _cmake_ and _git_ are required. The packages that need to be installed depend on the concrete Linux distribution:

* On **Debian based** distributions (Debian, Ubuntu, Mint...), packages _libc-dev_, _gcc_, _g++_, _make_, _cmake_ and _git_ are needed and you can use the command: `sudo apt-get install build-essential cmake git` to install them from the command line.

* On **Red Hat based** distributions (Red Hat, Fedora, CentOS...) the required packages can be installed with the command: `sudo yum install make gcc gcc-c++ kernel-devel cmake git`

* On **Arch Linux**: `sudo pacman -S base-devel cmake git`

* On **openSUSE**: `sudo zypper install --no-recommends gcc gcc-c++ make git` and then install `cmake` manually from http://cmake.org/cmake/resources/software.html#latest (cmake distributed in openSUSE is somehow weird ;)

* On **Mageia**: `sudo urpmi gcc gcc-c++ make cmake git`

* On **PCLinuxOS**: `sudo apt-get install gcc gcc-c++ make cmake git`

However, you can use any other package management tool (e.g. aptitude, zypper...), depending on the distribution you use.

# OS X
On OS X it is essential to have XCode and its Command Line Tools installed, additionally you will need to install [CMake](http://cmake.org).

<center>![Installing XCode Command Line Tools](http://i.imgur.com/ZVR7r.png)</center>

# Microsoft Windows
Below we are describing an installation on Windows XP, but it should be very similar for other versions of Windows as well.

## C and C++ compilers
As C and C++ compilers, we will use the ones provided by [MinGW](http://mingw.org) project.

Installation:

* Download the installer from http://sourceforge.net/projects/mingw/files/latest/download and execute it.
* When the installer offers an option to update the repository catalogues, choose that option:

<center>![Updating the repository catalogues](http://i.imgur.com/zTBdT.png)</center>

* In the _Select Components_ dialog, choose both C and C++ compilers:

<center>![Selecting components to install](http://i.imgur.com/COLMv.png)</center>

After the successful installation, you need to add the path to MinGW to your system `PATH` variable, so that it can be accessed from the command line.

* Open the item _System_ from the _Control Panel_. Then go to the tab _Advanced_ and open the item _Environment Variables_:

<center>![Selecting components to install](http://i.imgur.com/h7YNI.png)</center>

* In the part _System variables_ locate the variable _Path_ and add a string `;C:\MinGW\bin` at the end. Do not change the preceding values, just add this one to the end and then save the changes:

<center>![Selecting components to install](http://i.imgur.com/apcJ8.png)</center>

## CMake
Installation:

* Download the latest binary installer from http://cmake.org/HTML/Download.html#latest, concretely _Windows (Win32 Installer)_ and execute it.
* When installer offers an option to add CMake to the system `PATH` variable, choose an option to add it _for all users_:

<center>![Adding CMake to the PATH](http://i.imgur.com/hxxuS.png)</center>

## Git
To install Git, we will use the installer _Git for Windows_ from the project [msysGit](http://msysgit.github.com).

Installation: 

* Download the installer from http://code.google.com/p/msysgit/downloads/list?can=3&q=full+installer+official+git and execute it.
* When the installer offers a selection of components to install, don't change everything, but the _Additional icons_ options:

<center>![Selecting components to install](http://i.imgur.com/rdqgF.png)</center>

* When the installer offers options to adjusting the `PATH` environment, select the option _Run Git from the Windows Command Prompt_ (it's crucial to _not_ to select the third option, because it causes problems with _cmake_):

<center>![Adjusting the PATH environment](http://i.imgur.com/w0o95.png)</center>