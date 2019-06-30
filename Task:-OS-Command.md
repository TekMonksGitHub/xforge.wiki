This is a parallel task to execute an OS command.

The command is run on the underlying OS shell. Both Windows and UNIX OSs are supported. 

Errors are autodected and logged.

***
**Usage**
***
```
const {os_cmd} = require(`${CONSTANTS.EXTDIR}/os_cmd.js`);
...
...
os_cmd(the_command);
...
```
***