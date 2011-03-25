Building from source
---

**WARNING:** LuaDist is still in development and may not be in working condition when checking out from development repositories.

There are two modes of operation available. First mode is for bootstrapping the luadist deployment utility that offers complete package management functionality and automated dependency resolving. However this requires compilation of openssl and other dependencies you may not want.

The second mode of operation directly checks out repositories using git or available repository submodules and installs the modules without dependency handling. Using this approach you can tailor your distribution from ground up without unneeded dependencies.

Bootstraping LuaDist deployment tool
----------------
To build LuaDist with everything under version management the build process requires two steps. Please make sure your system has git, CMake 2.8 and a compiler toolchain available. On Ubuntu this requires git, cmake, build-essential.

```console
$ git clone git://github.com/LuaDist/Repository.git
$ cd Repository
$ git submodule update --init lua luafilesystem luadist md5 luasocket luasec openssl unzip
```

Step two. Bootstrap LuaDist using the install tool.

```console
$ ./install bootstrap
```

Once the installation finishes the _install folder should contain a fully versioned LuaDist distribution.

```console
$ cd _install
$ ./bin/luadist list # lists installed modules
$ ./bin/luadist search # lists online repository
$ ./bin/luadist install luaexpat # installs luaexpat   
```

Direct install without versioning.
----------------------------

To make a distribution containing luajit, luasocket and luafilesystem you can use the install utility directly:

```console
$ git clone git://github.com/LuaDist/Repository.git
$ cd Repository 
$ # No need to check out submodules
$ ./install luajit luasocket luafilesystem
```

Note that this mode of installation installs most recent versions of modules and does not handle dependencies automatically. If you checked out any of the modules using submodules the utility will use the local files, otherwise it will access remote git repositories. However, the installation script is able to install specific tags of modules. It is up to you to install correct dependencies, otherwise the distribution may be unusable.

```console
$ ./install md5-1.1.2 
$ ./_install/bin/lua
> require "md5"
```

Windows MinGW (Recommended)
---------------------------

2DO: Add windows variant of the install script

What Now ?
---------
For advanced use please see [[LuaDist: Use]] and [[LuaDist: Configuration]].

Uninstall
---------

Simply delete the deployment directory LuaDist is installed in. There are no components installed into the host operating system nor are any settings stored in the registry or /etc folder.