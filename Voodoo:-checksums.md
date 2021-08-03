zpaqfranz can choose (almost everywhere) different algorithms for hashing/checksumming.
Each of them has differences in speed and reliability, with the possibility of using HW acceleration (if the CPU supports it).  

_Why so many choices?_  
_Because it essentially depends on the speed of reading from the media. With an NVMe capable of reading 2000MB/s using SHA256 will limit to a maximum of 300MB/s. But if you use a magnetic disk with a maximum speed of 200MB/s you will NOT reduce the time by using a faster (but less reliable) algorithm._  

_Important note: when using the new zpaqfranz functions, capable of generating one thread per folder to be processed (-all), the overall speed can be much higher than the maximum sustainable from the media_

~speed reported is merely indicative, for my AMD 5950X, only a rough indication of relative performance.

## Short version: I (currently mid 2021) suggest -xxhash

Rough estimate when a (adding files)
```
Please note: zpaqfranz 52 is ~3,6% faster against ZPAQ 7.15 (on AMD 5950X)

Nothing          -verify
-crc32     +5%    +13% 
-xxhash    +7%    +14% 
-sha1     +52%    +60% 
-sha256  +106%   +113%
-blake3 ... depends on CPU maker!
```

### -sha1 
[Wikipedia](https://en.wikipedia.org/wiki/SHA-1)  
This is the default (if you do not select anything else).  
Fair speed (~500MB/s), very reliable.  
Collisions have been found, albeit in very special and limited cases.

### -xxhash  
[Home](https://github.com/Cyan4973/xxHash)  
The XXH3-128 bit.  
Very fast (~7000MB/s), it is thought to be reliable. 

### -crc32
[Wikipedia](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)  
The ancient but ubiquitous CRC-32.  
Very fast (~4000MB/s), reliable for detecting corruption, non so much for collisions.

### -crc32c
[Wikipedia](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)  
The "Castagnoli" version, with HW acceleration.  
Fastest (~8000MB/s), reliable for corruption, not for collisions  

### -blake3 
[Wiki](https://en.wikipedia.org/wiki/BLAKE_(hash_function)#BLAKE3)  
CPU intensive, but very reliable.  
On Intel CPUs faster then SHA-256.  
Please note: current implementation does NOT use SIMD or multithread. Maybe in the future...

### -sha256 
[Wiki](https://en.wikipedia.org/wiki/SHA-2)  
CPU intensive (~300MB/s), but the most reliable.  
In Europe it constitutes legal proof.  


### -whirlpool
[Wiki](https://en.wikipedia.org/wiki/Whirlpool_(hash_function))  
Very CPU intensive (~180MB/s), but very, very, very reliable.  
512-bit (64 byte) output. NOT made by NSA (as sha256)

