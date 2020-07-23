This is a highly parallel compilation task for minifying Javascript files. It can accept a bundle of files, and compile them in parallel. 

The supported compilers are
* Google Closure Compiler - Both Advanced and Simple modes are supported.

***
**Usage**
***
```
const {js_compile} = require(`${CONSTANTS.EXTDIR}/js_compiler.js`);
...
...
js_compile([JS File Paths As An Array], Output Directory);
...
...
```
***

The given Javascript files are run through the Javascript closure compiler and the output directory will contain the compiled files with the same names.