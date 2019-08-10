The Pro*C compilation is a highly parallel compilation task. It accepts a bundle of Oracle Pro*C files, and generates the corresponding C or C++ files using the Oracle Pro*C command.

***
**Usage**
***
```
const {proc_compile} = require(`${CONSTANTS.EXTDIR}/proc_compiler.js`);
...
...
proc_compile([Pro*C .pc Files As An Array], Pro*C compiler command, [Include Directories As An Array], Output Directory for generated code, Extension of the generated code - can be ".c" or ".cpp", Oracle DB login);
...
```
***

The task then runs the Oracle Pro*C compiler on all the given files and generates the corresponding C or C++ code.
