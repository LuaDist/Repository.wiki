Building Libraries
==============================

Building external dependencies and libraries is not trivial and requires either:

- that the external dependency has a detailed documentation how to build it
- you have a good understanding of make tools (autoconf, automake, etc.) 
- external dependencies use some other build tools e.g. SCons, Bakefiles etc. for building

At least moderate knowledge of CMake is recomended.
If you fulfill above criteria then all you have to do is:

- define project name, usually the name of the module
- include [dist.cmake](https://github.com/LuaDist/luadist/blob/master/dist.cmake)

    - this will set up all variables that contain installation paths		
- check platform/compiler specifics 
- generate a configuration header if needed (requires to write down a template file of the configuration header)
- instruct CMAKE to search for external dependencies if needed

    - check if external dependencies were found
- create the library
- link library against other external dependencies
- write commands for installing library and other files	
	 
Here is an commented example for the [Expat](https://github.com/LuaDist/libexpat/blob/master/CMakeLists.txt) library:
  
1. step: Write a configuration template file: expat_config.h.cmake

	This file contains defines like this

		/* Define to 1 if you have the `bcopy' function. */
		#cmakedefine HAVE_BCOPY ${HAVE_BCOPY}

	and during configuration phase is evaluated to e.g.

		#define HAVE_BCOPY 1
		
	depending whether compiler finds bcopy function.

2. step: Write CMakeLists.txt

        # Copyright (C) 2007-2009 LuaDist.
        # Created by Peter Kapec
        # Redistribution and use of this file is allowed according to the terms of the MIT license.
        # For details see the COPYRIGHT file distributed with LuaDist.
        # Please note that the package source code is licensed under its own license.
        PROJECT(libexpat C) # projects name

        # CMake configuration:
        CMAKE_MINIMUM_REQUIRED(VERSION 2.6 )	# set minimum CMake version
        SET (CMAKE_ALLOW_LOOSE_LOOP_CONSTRUCTS true)	# make easiet to write IF's

        # Where to install module parts:
        SET (INSTALL_DATA . CACHE PATH "Directory the package can store documentation, tests or other data in.")
        SET (INSTALL_DOC ${INSTALL_DATA}/doc CACHE PATH "Recommended directory to install documentation into.")
        SET (INSTALL_LIB lib CACHE PATH "Directory for external libraries.")
        SET (INSTALL_INC include CACHE PATH "Directory for library headers.")

        # Generating expat_config.h file:
        MESSAGE("Configure: Expat - generating expat_config.h:")
        # include functions for checking stuff
                INCLUDE (CheckIncludeFiles)     # check for headers
                INCLUDE (CheckFunctionExists)	# check for functions
                INCLUDE (CheckSymbolExists)     # check for symbols
                INCLUDE (TestBigEndian)         # check endiandnes
                INCLUDE (CheckTypeSize)         # check size of types

		TEST_BIG_ENDIAN(ENDIAN_TEST)	# check endiandness and set byte order
		IF(ENDIAN_TEST)
			SET(BYTEORDER 4321)	
		ELSE()
			SET(BYTEORDER 1234)
		ENDIF()

		CHECK_FUNCTION_EXISTS(bcopy HAVE_BCOPY)	# check if bcopy exist
		CHECK_INCLUDE_FILES (dlfcn.h HAVE_DLFCN_H)	# check if dlfcn.h header exist
		CHECK_INCLUDE_FILES (fcntl.h HAVE_FCNTL_H)
		CHECK_FUNCTION_EXISTS(getpagesize HAVE_GETPAGESIZE)	# check if function getpagesize exist
		CHECK_INCLUDE_FILES (inttypes.h HAVE_INTTYPES_H)
		CHECK_FUNCTION_EXISTS(memmove HAVE_MEMMOVE)
		CHECK_INCLUDE_FILES (memory.h HAVE_MEMORY_H)
		CHECK_FUNCTION_EXISTS(mmap HAVE_MMAP)
		CHECK_INCLUDE_FILES (stdint.h HAVE_STDINT_H)
		CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
		CHECK_INCLUDE_FILES (strings.h HAVE_STRINGS_H)
		CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
		CHECK_INCLUDE_FILES ("sys/stat.h" HAVE_SYS_STAT_H)
		CHECK_INCLUDE_FILES ("sys/types.h" HAVE_SYS_TYPES_H)
		CHECK_INCLUDE_FILES (unistd.h HAVE_UNISTD_H)
		SET(PACKAGE_BUGREPORT "expat-bugs@libexpat.org")
		SET(PACKAGE_NAME "expat")
		SET(PACKAGE_STRING "expat 2.0.0")
		SET(PACKAGE_TARNAME "expat")
		SET(PACKAGE_VERSION "2.0.0")
		CHECK_INCLUDE_FILES("stdlib.h;stdarg.h;string.h;float.h" STDC_HEADERS)

		#WARNING: Following tests might NOT be the original test as found in original ./configure script!
		#TODO: Someone has to check it, pliz (I'm not an automake guru).

		# how to check WORDS_BIGENDIAN ? maybe:
		SET(WORDS_BIGENDIAN ${ENDIAN_TEST})

		# TODO:
		#/* Define to __FUNCTION__ or "" if `__func__' does not conform to ANSI C. */
		#cmakedefine __func__

		# TODO:
		#/* Define to empty if `const' does not conform to ANSI C. */
		#cmakedefine const

		#/* Define to `long' if <sys/types.h> does not define. */
		CHECK_TYPE_SIZE("off_t" SIZEOF_OFF_T)								# check size of off_t
		IF(HAVE_SIZEOF_OFF_T)
			SET (HAVE_OFF_T 1)
		ELSE(HAVE_SIZEOF_OFF_T)
			SET (HAVE_OFF_T 0)
			SET (off_t "long")
		ENDIF(HAVE_SIZEOF_OFF_T)

		#/* Define to `unsigned' if <sys/types.h> does not define. */
		CHECK_TYPE_SIZE("size_t" SIZEOF_SIZE_T)
		IF(HAVE_SIZEOF_SIZE_T)
			SET (HAVE_SIZE_T 1)
		ELSE(HAVE_SIZEOF_SIZE_T)
			SET (HAVE_SIZE_T 0)
			SET (size_t "unsigned")
		ENDIF(HAVE_SIZEOF_SIZE_T)

		# all checks have been tested (all variables from expat_config.h.cmake were set)
		# so replace all #cmakedefine's in xpat_config.h.cmake with correct walues
		CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/expat_config.h.cmake ${CMAKE_CURRENT_BINARY_DIR}/expat_config.h)	
			# CONFIGURE_FILE operates on CONFIGURE_FILE(source_file destination_file) where
			# source_file - uses ${CMAKE_CURRENT_SOURCE_DIR} path - it is our source dir
			# destination_file - uses ${CMAKE_CURRENT_BINARY_DIR} path - we are doing out-of-source build, so this won't polute Expat sources 

        MESSAGE("Configure: Expat - done.")
        # end of generating expat_config.h file:

        # Expat library

        # set include path to include lib directory and our build directory stored in ${CMAKE_CURRENT_BINARY_DIR}
        INCLUDE_DIRECTORIES (${CMAKE_CURRENT_SOURCE_DIR}/lib ${CMAKE_CURRENT_BINARY_DIR}) 

        # if we are using MS compilers we need a .def file
        IF(MSVC)
                SET(DEF_FILE lib/libexpat.def)
        ENDIF()

        # Expat library consist of these 3 files
        SET(SRC_EXPATLIB lib/xmlparse.c lib/xmlrole.c lib/xmltok.c)

        # add -DHAVE_EXPAT_CONFIG_H to compiler to tell we have our own expat_config.h file
        ADD_DEFINITIONS(-DHAVE_EXPAT_CONFIG_H )

        # create the expat library using source files stored in ${SRC_EXPATLIB} and add .def file stored in ${DEF_FILE} if necessary
        ADD_LIBRARY(expat SHARED ${SRC_EXPATLIB} ${DEF_FILE})

        # Install library
        INSTALL(TARGETS expat DESTINATION ${INSTALL_LIB}) 
        # Install headers
        INSTALL(FILES lib/expat.h lib/expat_external.h DESTINATION ${INSTALL_INC})
        # Install docs
        INSTALL(FILES COPYING Changes README DESTINATION ${INSTALL_DATA})
        INSTALL(DIRECTORY doc/ DESTINATION ${INSTALL_DOC})

### Note: 
This tutorial is relatively simple and shows only some aspects.
It is a guide how to proceed and other libraries may require you to write more complex scripts, 
epsecially when you need to select files or compiler flags for platform/copiler specifics.
Please see other libraries providied by LuaDist for examples.
Alternatively you can submit an issue to the [Repository](https://github.com/LuaDist/Repository/) if you need help.
