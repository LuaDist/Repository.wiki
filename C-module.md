Building C modules
========================

Writing CMake scripts for installing C modules without dependenies is very straightforward. The following steps are required:

- Define project name - This is usually equal to the name of the module.

- Include [dist.cmake](https://github.com/LuaDist/luadist/blob/master/dist.cmake)

	- This file will set up all variables that contain instalation paths recommended to be used with LuaDist.

	- Additionally it will define a helper macro for creating Lua C-based modules.

- Create the module using a macro

- Write commands for installing module and other files

For example here is the CMake script for building the [LPeg](https://github.com/LuaDist/lpeg/blob/master/CMakeLists.txt) module:

	# Define projects name
	# The C tells CMAKE to check for C compilers
	PROJECT(lpeg C)
	
	# Define minimun version of CMAKE for compatibility
	CMAKE_MINIMUM_REQUIRED (VERSION 2.6)

	# Include dist.cmake - defines LuaDist related macros and install paths
	INCLUDE(dist.cmake)

	# creates a Lua module:
	# first parameter is module's name (the name that can be required in Lua)
	# second and following parameters are the source files (here only one file)
	# last parameter is a .def file for exporting symbols from dll produced by MS compilers
	ADD_LUA_MODULE(lpeg lpeg.c lpeg.def)

	# adds a test, this is optional
	ADD_LUA_TEST(test.lua)

	# install files similarly to pure Lua modules
	# Notice that the TARGETS install type needs to be used to install modules.
	INSTALL(TARGETS lpeg DESTINATION ${INSTALL_CMOD})	# TARGETS specifies modules created by ADD_LUA_MODULE macro
	INSTALL(FILES re.lua DESTINATION ${INSTALL_LMOD})
	INSTALL(FILES re.html lpeg.html lpeg-128.gif DESTINATION ${INSTALL_DOC})
	INSTALL(FILES test.lua DESTINATION ${INSTALL_TEST})

Notes
-----

If a module is build from multiple files, e.g. md5 module, the following form can be used:

	# Multiple files in subdirectory
	ADD_LUA_MODULE(core src/md5.c src/md5lib.c src/md5.def)

Additionally file paths can be stored as a list in a variable and passed into the macro. You can find out more abut CMake by reading the [full documentation](http://cmake.org/cmake/help/documentation.html).