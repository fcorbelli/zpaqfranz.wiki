_As often common zpaqfranz behaves differently, if the executable name is dir or robocopy_

### If the (non Windows) executable is named "dir" act (just about)... like Windows' dir
_Beware of collisions with other software "dir"  
You can simply write the zpaqfranz executable itself in the /usr/bin or /usr/local/bin folder (depends on your system), or create a symbolic link  
Now you can (on *nix) write something like **dir /tmp /s /os**_

***
### If the (non Windows) executable is named "robocopy" runs... some kind of robocopy-like.
_ex **robocopy /tmp/zp /tmp/backup1 /tmp/backup2**_
### BEWARE: those are WET RUNS (-kill automagically enabled), with -space enabled!

