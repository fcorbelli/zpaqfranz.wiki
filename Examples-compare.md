### Compare master directory d0 against slaves d1,d2,d3:  
zpaqfranz c c:\\d0 k:\\d1 j:\\d2 p:\\d3

### Multithread compare: 
zpaqfranz c c:\\d0 k:\\d1 j:\\d2 p:\\d3 -all

### Hashed ("hard") compare d0 against d1,d2,d3:  
zpaqfranz c c:\\d0 k:\\d1 j:\\d2 p:\\d3 -checksum

### Hashed ("hard") compare d0 against d1,d2,d3 with crc32c:  
zpaqfranz c c:\\d0 k:\\d1 j:\\d2 p:\\d3 -checksum -crc32c

### Hashed ("hard") compare d0 against d1,d2,d3 with sha256:  
zpaqfranz c c:\\d0 k:\\d1 j:\\d2 p:\\d3 -checksum -sha256
