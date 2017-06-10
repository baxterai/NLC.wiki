Dependencies Introduction
=================================

The source for OpenNLC is written in ISO C++, some of which may require ISO/IEC 14882:2011 (C++11).

OpenNLC requires all of GIA's dependencies to be pre-installed (see [opengia.net](http://opengia.net) for more information). Their installation instructions are provided on the [OpenGIA Dependencies](https://github.com/baxterai/openGIA/wiki/Dependencies) wiki page. Optional dependencies for OpenGIA are found on the [OpenGIA Files](https://github.com/baxterai/openGIA/wiki/Files) wiki page. 


OpenNLC Compilation
=================================

Compile OpenNLC.exe

	(Linux Only)
	open SHAREDglobalDefs.h,
		ensure #define LINUX is added
		ensure only #define COMPILE_NLC is uncommented
	copy makefile.OpenNLC makefile
	./clear.bat (rm *.o)
	make

	(Windows Only)
	open SHAREDglobalDefs.h
		ensure #define LINUX is commented out
		ensure only #define COMPILE_NLC is uncommented
	Open NLC.sln
	Build All

*Important preprocessor definitions to consider before compilation;*

	#define LINUX
 
