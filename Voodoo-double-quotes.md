# Use the double quotes, especially on *nix systems!
## and even more when using wildcard characters such as * and ?

- zpaqfranz a "/tmp/test_???" /whatever -only "*.cpp"
- zfsadd /tmp/kong.zpaq "tank/d@2021" "--60d"

***


Translation

When command-line strings are entered, there are differences between 
Windows and *nix.

On the latter, the "explosion" of wildcards normally takes place 
BEFORE programs are started.

This happens because the relevant shells (bash, etc.) process parameters 
and pass them to the program (zpaqfranz in this case) already expanded.  
Enclosing characters in double quotes preserves the literal value of all 
characters within the quotes, with the exception of $, `, \

Actually, the situation is much more complex, but I don't want to go into too much detail.

In Windows, however, the parameters are passed to the program as they are.

Therefore, sometimes, you write on *nix as you would on Windows, 
getting different results or even wrong one.

A few examples I hope will better clarify the fundamental importance of 
appropriately using the " on *nix

### "test_????.zpaq" is good  
### test_????.zpaq   is BAD  

### "*francia*"      is good  
### *francia*        is BAD  

## This is OK on Windows, but not on Linux
### zpaqfranz a z:\test_??? * -only *.cpp

You have to write something like that
### zpaqfranz a "/tmp/test_???" /whatever -only "*.cpp"

This is good
### zfsadd /tmp/kong.zpaq "tank/d@2021" "--60d"

There is a bit of heuristics inside zpaqfranz to make some commands  
run on *nix with the same logic as on Windows but It is partial,  
precisely because the   parameters arrive "pre-digested" on *nix.

Short version: Luke, in addition to using the Force, uses double quotes!