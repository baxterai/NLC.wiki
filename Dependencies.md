Dependencies Introduction
=================================

The source for OpenNLC is written in ISO C++, some of which may require ISO/IEC 14882:2011 (C++11).

OpenNLC requires all of GIA's dependencies to be pre-installed (see opengia.net for more information).
 

OpenNLC Compilation
=================================

Compile OpenNLC.exe

	(Linux Only)
	open SHAREDglobalDefs.h,
		ensure #define LINUX is added
		ensure only #define COMPILE_NLC is uncommented
	copy makefile.NLC makefile
	./clear.bat (rm *.o)
	make / compileNLC.bat

	(Windows Only)
	open SHAREDglobalDefs.h
		ensure #define LINUX is commented out
		ensure only #define COMPILE_NLC is uncommented
	Open NLC.sln
	Build All

*Important preprocessor definitions to consider before compilation;*

	#define LINUX
 
