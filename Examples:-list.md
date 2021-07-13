By default zpaqfranz extract (but does not overwrite) data where it was originally.

### Extract into folder z:\muz7\
zpaqfranz x z:\1.zpaq -to z:\muz7\

### 0-bytes files (check restoration):  
zpaqfranz x z:\1.zpaq -to z:\muz7\ -kill

### Extract into single directory:  
zpaqfranz x z:\1.zpaq -to z:\muz7\ -flat

### Extract without utf,<255,.eml:  
zpaqfranz x z:\1.zpaq -to z:\muz7\ -utf -fix255 -fixeml

### Extract forcing overwrite:
zpaqfranz x z:\1.zpaq -to z:\muz7\ -force

### Extract version 3:   
zpaqfranz x z:\1.zpaq -to z:\muz7\ -until 3

### Extract last versions of multipart:  
zpaqfranz x "z:\a_???" -to z:\ugo\
_Beware of double quote_  

### Extract into muz7 every versions:
zpaqfranz x z:\1.zpaq -to z:\muz7\ -all

### Show the filelist (if any):  
zpaqfranz x z:\1.zpaq -filelist

### Show the filelist (if any) of v3:
zpaqfranz x z:\1.zpaq -filelist -until 3

### Copy all *.xls into new archive:  
zpaqfranz x z:\1.zpaq *.xls -repack onlyxls.zpaq