Test the archive content in a very paranoid fashion.  
The ZPAQ reference decompressor is used to extract the various blocks in RAM and check them.  
In other words, do not use the 7.15 algorithm to decompress, but that of unzpaq206, so as to avoid the risk of 'silent' bugs.  
Essentially it is similar to extracting the entire archive into a temporary folder.  
The amount of RAM can quickly become unmanageable.  
Doesn't support multifile lile ????.  
Shows an estimate of the RAM used (not very precise) during the operation.  
For each file will output the SHA-1 of the virtually extracted one.  
It is normally used in combination with add() -checksum, which stores the SHA-1 codes, to make a comparison.  
It warns on Win32 systems (with RAM limits) and refuses to run on ESXi. 


### -verify 
Next level of paranoia: check SHA-1 against a re-read from filesystem. 
Essentially it is equivalent to extracting the contents of the archive in a temporary folder, and then checking that the SHA-1 codes correspond to those present in the initial folder and that, finally, they are the same ones stored in the archive (if you use -checksum during the add() to store SHA1).

_Future: extension with XXH3_