As a reminder, this is not Softfloat 3a.  While functions in this library largely operate as described in the Softfloat 3a documentation, there are some differences.  And in addition to the functional changes described in [Changed Functions](https://github.com/hercules-390/SoftFloat-3a/wiki/Changed-Functions), you should keep the following in mind.

####Two header files appear twice in Visual Studio 2015

When this repository is cloned, Cmake'd, and opened in Visual Studio 2015, softfloat.h and specialize.h appear twice in the solution navigator.  If you need to change either of these files, be sure to change the version stored in the hercsource directory.  The build process for the library will use that version and ignore any changes made to the other header file.

####No Support For extF80

There is no support for the extF80 floating point format in the library created from this repository.  The extF80 format is a quad-precision floating point format defined by Intel for its various products.  There is no mention of extF80 in the z/Architecture Principles of Operation.  While the source for extF80 is preserved in this repository for reference purposes, that source has not been modified and is not included in the built library.  

#####No Support for Pass-by-Pointer

Softfloat 3a includes versions of the 128-bit routines that accept pointers to the operands and result rather than using pass-by-value and returning a function result.  These routines include an "M" in their names, _e.g.,_ f128M_add() instead of f128_add().  

The pass by pointer routines have not been modified to conform to the requirements of the z/Architecture, nor are they included in the library built from this repository.  