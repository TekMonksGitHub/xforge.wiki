The C/C++ compilation is a highly parallel compilation task. It can accept a bundle of files, and compile them in parallel. 

The supported compilers are
* Clang
* GCC
* Oracle CC
* MSVC (Windows)
* Intel C/C++
* IBM C/C++


***
**Usage**
***
```
const {c_cpp_compile} = require(`${CONSTANTS.EXTDIR}/c_cpp_compiler.js`);
...
...
c_cpp_compile([C or C++ File Paths As An Array], C/C++ compiler command with options, [Include Directories As An Array], Output Directory, Output Extension, True|False: True if Windows and False otherwise);
...
...
c_cpp_link(C/C++ linked command with options, [List of object files to link], Output File Path and Name, isWindows);
...
```
***

The output extension and windows flag can be skipped. If output extension is not specified then a ```.o``` extension is assumed. And by default, the task assumes it is being run on a non-Windows platform.

XForge uses a two stage build process for C/C++. 

The `c_cpp_compile` compiles the files without linking the final executable. The `c_cpp_link` must be used to link the files into the file executable. 