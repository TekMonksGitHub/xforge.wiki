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
c_cpp_compile([C or C++ File Paths As An Array], C/C++ compiler command, [Include Directories As An Array], Output Directory, Output Extension, True|False, True if Windows and False otherwise);
...
```
***

The output extension and windows flag can be skipped. If output extension is not specified then a ```.o``` extension is assumed. And by default, the task assumes it is being run on a non-Windows platform.

Since most C/C++ compilers are capable of running the linker as a subprocess themselves, this task can also be used for linking.