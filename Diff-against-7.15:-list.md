With files run a compare (check) of the archive's 
content against one or more directory.
In fact this is a 'verify' more than a 'list'
The comparison is much faster than the standard, 
as it only performs a block calculation of the SHA1 codes 
of the file present in the filesystem, 
while those archived are not extracted. 
It also checks the CRC-32, 
to intercept any (very rare) SHA1 collisions.
After add() you can list() with just the same
parameter and do a very quick (but safe)
verify.
zpaqfranz a z:\1.zpaq c:\z
zpaqfranz l z:\1.zpaq c:\z
It's possible to search by 
-comment something,
filter -
find pippo (just like |grep -i pippo),
-replace pluto replace 'pippo' with 'pluto'