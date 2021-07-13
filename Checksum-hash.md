zpaqfranz can choose (almost everywhere) different algorithms for hashing/checksumming.
Each of them has differences in speed and reliability, with the possibility of using HW acceleration (if the CPU supports it).  
Maximum speed reported is merely indicative, for a AMD 5950X, it provides a rough indication of relative performance.


### -sha1 
[Wikipedia](https://en.wikipedia.org/wiki/SHA-1)  
This is the default (if you do not select anything else).  
Fair speed (max ~500MB/s fast CPU), very reliable  
Collisions have been found, albeit in very special and limited cases 

### -xxhash  
[Home](https://github.com/Cyan4973/xxHash)  
The XXH3-128 bit.  
Very fast (max ~7000MB/s fast CPU), reliable

### -crc32
[Wikipedia](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)  
The ancient but ubiquitous CRC-32
Very fast (max ~4000MB/s fast CPU), reliable for detecting corruption, non so much for collisions.

### -crc32c
[Wikipedia](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)  
The "Castagnoli" version, with HW acceleration.
Fastest (max ~8000MB/s fast CPU), reliable for corruption, not for collisions  

### -sha256 
[Wiki](https://en.wikipedia.org/wiki/SHA-2)  
Rather slow (max 300MB/s fast CPU), but the most reliable. In Europe it constitutes legal proof 