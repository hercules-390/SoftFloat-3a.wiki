The source directory and its subdirectories are the original Softfloat 3a package, distributed under the terms of the its original BSD license.  Minor changes have been made in the include statements at the beginning of each file.  

All modified and new materials are contained in the hercsources directory, including modified header files.  

Should you wish to modify additional Softfloat 3a files, you will need to copy the file to be modified to the hercsources directory and change the CMakeLists.txt file to reflect the newly modified file.

For clarity of modifications versus original code, you should bracket all changed code with "#ifdef IBM_IEEE/#else/#endif" preprocessor directives.  See any of the currently modified files for an example.  

The current Softfloat package distribution may be found here: 

* [http://www.jhauser.us/arithmetic/SoftFloat.html](http://www.jhauser.us/arithmetic/SoftFloat.html)

Note that Softfloat 3b is current; the additions and corrections included in Softfloat 3b are not required for a build of Hercules that conforms to z hardware.  