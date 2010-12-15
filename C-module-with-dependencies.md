Building C-based Module with Dependencies
=========================================

CMake scripts can search for required files and libraries when building to satisfy the modules dependencies. Dependencies can be provided by LuaDist itself or by other means, for example by using the host operating system package manager. The following steps are usually needed to build modules with dependencies:

- Define project name - usually the name of the module.

- Include [dist.cmake](https://github.com/LuaDist/luadist/blob/master/dist.cmake).

	- This file will set up all variables that contain instalation paths recommended to be used with LuaDist.

	- Additionally it will define a helper macro for creating Lua C-based modules.

- Instruct CMake to search for dependencies.
- Check if all external dependenies were found.
- Create a module using the provided macro.
- Link module against external dependencies.
- Write commands for installing module and other files.

Here is an commented example fo the [LuaExpat](https://github.com/LuaDist/luaexpat/blob/master/CMakeLists.txt) module:

	# Define projects name
	# The C tells CMake to check for C compiler
	PROJECT(luaexpat C)

	# Define minimun version of CMAKE for compatibility
	CMAKE_MINIMUM_REQUIRED (VERSION 2.6)

	# Include dist.cmake - defines LuaDist related macros and install paths
	INCLUDE(dist.cmake)

	# LuaExpat needs Lua but that dependency is conveniently provided by the ADD_LUA_MODULE macro. 
	# Additionally luaexpat depends on the Expat library so lets search for it
	FIND_PACKAGE (EXPAT REQUIRED) # REQUIRED ensures that Expat must be found
	INCLUDE_DIRECTORIES (${EXPAT_INCLUDE_DIR}) # We need Expats's headers, so include them

	# Build LuaExpat module
	ADD_LUA_MODULE(lxp src/lxplib.c src/lxp.def)
	TARGET_LINK_LIBRARIES(lxp ${EXPAT_LIBRARIES})

	# Install LuaExpat
	INSTALL (TARGETS lxp LIBRARY DESTINATION ${INSTALL_CMOD})		# install the lxp module, that is build above
	INSTALL (FILES src/lxp/lom.lua DESTINATION ${INSTALL_LMOD}/lxp)	# install the Lua module part
	INSTALL(FILES README DESTINATION ${INSTALL_DATA})					# install README file
	INSTALL(DIRECTORY doc/ DESTINATION ${INSTALL_DOC})					# install content of doc directory into directory for documentations
	INSTALL(DIRECTORY tests/ DESTINATION ${INSTALL_TEST}) 				# install test files from tests directory into directory for tests


Notes
-----

### FIND_PACKAGE functionality
Finding external dependencies (libraries) is done by calling CMake's FIND_PACKAGE(XYZ) function, where XYZ is the name of the external dependency. 

CMake's installation contains a large set of prepared scripts that are capable to find many existing external dependencies - see [CMake's documentation](http://cmake.org/cmake/help/cmake-2-8-docs.html)
	
In our example if FIND\_PACKAGE(EXPAT) finds Expat, then the variable EXPAT\_FOUND will be set, otherwise EXPAT\_NOTFOUND will be set. 
	
If the external dependency is optional (the module can be build without it), then we can use following form:

	FIND_PACKAGE(EXPAT)
	IF(EXPAT_FOUND)
		# Expat was found, so we can use it.
	ELSE()
		# Expat was NOT found...
	ENDIF()	
	
All CMake's calls to FIND_PACKAGE(XYZ) usually set at least the following 3 variables:

	XYZ_FOUND	# XYZ found
	XYZ_INCLUDE_DIR # stores path to XYZ's headers
	XYZ_LIBRARIES   # stores XYZ's libraries
	
Please see into CMake's find scripts what they define, because there are often more variables that are set up.
	
Using the REQUIRED directive the external dependency must be found if it is not found, then the build process will fail with an error message.

### Searching for depencencies
If you need to find an external dependency that is not already included in CMake FIND_PACKAGE functionality, you can write a find script similar to those installed by CMake - they are well documented.
	
You do this by searching for headers and libraries with two commands. E.g. for the [lmapm](https://github.com/LuaDist/lmapm/blob/master/CMakeLists.txt) module we need to find [mapm](https://github.com/LuaDist/mapm/blob/master/CMakeLists.txt) library and mapm header:
	
	# search for m_apm.h header and store the path to this header into MAPM_INCLUDE_DIR variable
	FIND_PATH(MAPM_INCLUDE_DIR NAMES m_apm.h) 
	
	# search for mapm library (may be named mapm or libmapm; sufix is identified by CMake) 
	# and store the path to this library into MAPM_LIBRARY variable
	FIND_LIBRARY(MAPM_LIBRARY NAMES mapm libmapm)

See CMake's documentation and existing find scripts in CMake for details.



	
