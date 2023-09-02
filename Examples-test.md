### Test last version:   
zpaqfranz t z:\1.zpaq

### Test all versions:  
zpaqfranz t z:\1.zpaq -all

### Compare against filesystem: 
zpaqfranz t z:\1.zpaq -verify

### Highly reliable (fast) compare with chunked-SHA-1 (list, nz the source dir): 
zpaqfranz t z:\1.zpaq c:\nz  

### Extract files into y:\muro folder, check for errors  
zpaqfranz t z:\k2.zpaq -to y:\muro -paranoid -verbose  
_This is maybe the most extreme paranoid-level check. Will do a full-restore of everything_