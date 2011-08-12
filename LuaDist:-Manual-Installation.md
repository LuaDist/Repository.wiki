Obtaining LuaDist
---

LuaDist project is not about the luadist deployment tool but about the packages. Every package in LuaDist [Repository](https://github.com/LuaDist/Repository) can be built manually without the deployment tool, provided you supply all the dependencies mentioned in dist.info. The following example should illustrate basic use of dists outside of the luadist project.

Requirements are: [CMake 2.8+](http://www.cmake.org), C/C++ compiler (gcc, mingw, intel  
etc), make or any CMake supported IDE.

Example: Building lua-5.1.4
---
First download lua-5.1.4 from the GitHub [downloads](https://github.com/LuaDist/lua/downloads) page. Alternatively check it out as usual using git. Unpack the package and enter its directory so you see CMakeLists.txt and dist.info files.

In order to keep the source clean we will prepare a build directory, this practice is known as _out of source build_:

```console
 > mkdir _build
 > cd _build
```

Now CMake can be used to generate make/nmake or IDE project files (check cmake --help listing an its -G options available on your system). I will show the use of make and nmake command line builds. Additional variables can be set to control the build, for example we want to install into ../_install directory.

Building on unix/linux/cygwin/osx:

```console
 > cmake .. -DCMAKE_INSTALL_PREFIX=../_install - 
DCMAKE_BUILD_TYPE=Release
 > cmake --build .
```

Building on Windows (start from initialized compiler environment):

```console
 > cmake .. -G "NMake Makefiles" -DCMAKE_INSTALL_PREFIX=../_install -DCMAKE_BUILD_TYPE=Debug
 > cmake --build .
```

Building on Windows using MinGW (recommended)

```console
 > cmake .. -G "MinGW Makefiles"
 > cmake --build .
```

Generally CMake builds are very flexible and many aspects of the build can be configured using the -D[CMAKE_VARIABLE] syntax. Alternatively you can use ccmake/cmake-gui instead of cmake that allows you to interactively set any other variables of the build.

