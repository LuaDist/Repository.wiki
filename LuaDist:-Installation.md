Building from source
---

**WARNING:** LuaDist is still in development and may not be in working condition when checking out from development repositories.

Clone the Bootstrap repository
----------------

```console
> git clone git://github.com/LuaDist/Bootstrap.git
> cd Bootstrap
> git submodule update --init
```

Unix, OSX, Linux, Cygwin ...
----------------------------

On most Unix based systems a C compiler, make and CMake need to be installed. For Debian based Linux distribution this means to install _gcc_, _make_ and _cmake_ packages.

Building LuaDist is simple using the provided _build_ script. Simply extract the sources and run:

```console
> ./build
```

Once LuaDist is built it will be installed into _\_install_ subdirectory. To test the result we try to build a new deployment with LuaJIT in it on the Desktop.

```console
> cd _install/luadist-*/bin
> ./luadist ~/Desktop/LuaJIT install luajit
> cd ~/Desktop/LuaJIT/bin
> ./lua -e "print(jit.version)"
```

LuaDist deployment directories are self contained and can be moved around without the need to install components into the host operating system. To install LuaDist simply copy the directory into your home directory.

Windows MinGW (Recommended)
---------------------------

For building LuaDist on systems running Windows we recommend using the [MinGW](www.mingw.org) compiler. However most users will find it easier to install MinGW using a installer available from [TDM](http://www.tdragon.net/recentgcc/). Next, [CMake](http://www.cmake.org) needs to be installed. Make sure you include it in our environment when the installer asks.

Building LuaDist can now be started using the _build.bat_ script. Simply extract sources and run:

```console
> build.bat
```

Once LuaDist is built it will be installed into _\_install_ subdirectory. To test the result we try to build a new deployment with LuaJIT in it.

```console
> cd _install/luadist-*/bin
> luadist C:/LuaJIT install luajit
> cd C:/LuaJIT/bin
> ./lua -e "print(jit.version)"
```

LuaDist deployment directories are self contained and can be moved around without the need to install components into the host operating system. To install LuaDist simply copy the directory into your home directory. 

What Now ?
---------
For advanced use please see [Configuration](LuaDist: Configuration) and [Use](LuaDist: Use).

Uninstall
---------

Simply delete the deployment directory LuaDist is installed in. There are no components installed into the host operating system nor are any settings stored in the registry or /etc folder.