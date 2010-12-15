Building pure Lua modules
=========================
The CMake script for installing pure modules is easy.

All you have to do is:

- define project name - usually the name of the module.

- include [dist.cmake](https://github.com/LuaDist/luadist/blob/master/dist.cmake) - this file provides macros relevant to LuaDist and will set up all variables that contain instalation paths.

- write commands for installing module's files.

Here is an commented example fo the [Abelhas](https://github.com/LuaDist/abelhas/blob/master/CMakeLists.txt) module:

	# Define projects name
	# The NONE tells CMake to not check for compilers as they are not needed
	PROJECT(abelhas NONE)

	# Define minimun version of CMake for compatibility
	CMAKE_MINIMUM_REQUIRED (VERSION 2.6)

	# Include dist.cmake - defines some macros and install paths
	INCLUDE(dist.cmake)

	# All is set up, so install:

	# Install file pso.lua into modules directory
	INSTALL (FILES pso.lua DESTINATION ${INSTALL_LMOD})

	# Install files README COPYING to data directory
	INSTALL (FILES README COPYING DESTINATION ${INSTALL_DATA})

	# Install all files from examples directory
	INSTALL (DIRECTORY examples/ DESTINATION ${INSTALL_EXAMPLE})

	# Install the content of the doc directory
	INSTALL (DIRECTORY doc/ DESTINATION ${INSTALL_DOC})


That's all. So you just specify what files have to be installed and where with the INSTALL command.

For INSTALL command see details in CMake's documentation, to sumarize:

This syntax is used to install specific files:
	INSTALL (FILES path_to_file1 path_to_file2 ... DESTINATION ...)

The following syntax is used to install the content of a directory (installs content of directory, but NOT the directory itself)
	INSTALL (DIRECTORY directory/ DESTINATION ...)

And the last syntax will install the directory and it's content
	INSTALL (DIRECTORY directory DESTINATION ...)

If you want to install a lua based application into INSTALL_BIN please mind the following recomendations.

- Add _#!/usr/bin/env lua_ at the beggining of your app launcher script

- Install programs using the following syntax:

		INSTALL (PROGRAMS file DESTINATION ${INSTALL_BIN})

- Do not use .lua suffix
