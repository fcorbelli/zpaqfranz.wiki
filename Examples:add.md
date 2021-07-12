Starting from build 52 (by default) zpaqfranz will store the CRC-32 and XXH3 codes of each file, without significant slowdown.
This information, if present, can be shown with appropriate switches of the command l (list). See related examples


### Add two folders to archive, default compression:          
zpaqfranz a z:\1.zpaq c:\data\* d:\pippo\*

### Add one folder, NO compression (only deduplication):          
zpaqfranz a z:\1.zpaq c:\nz\* -m0

### Add one folder, better compression
zpaqfranz a z:\1.zpaq c:\nz\* -m2

### Add folder, storing full hash SHA1:  
zpaqfranz a z:\2.zpaq c:\nz\ -checksum  
_Deprecated: the SHA-1 code of each file will be stored (as in versions prior to 52), but with a significant slowdown._

### Add folder, then verification:       
zpaqfranz a z:\3.zpaq c:\nz\ -test

### Add two files:                       
zpaqfranz a z:\4.zpaq.zpaq c:\vecchio.sql r:\1.txt  
_Note: files, not folders_

### Add as zpaq 7.15 (no checksum):      
zpaqfranz a z:\5.zpaq c:\audio -715  
_Disable zpaqfranz extensions. Do not store CRC-32 and XXH3 (faster), do not ignore .zfs and ADS etc_

### Add and mark version:                
zpaqfranz a z:\6.zpaq c:\data\* -comment first_copy

### Add by a VSS (Windows admin):        
zpaqfranz a z:\7.zpaq c:\users\utente\* -vss

### Add folder with timestamping (zfs):  
zpaqfranz a z:\8.zpaq c:\data\* -timestamp 2021-12-30_01:03:04

### Create multipart archive:            
zpaqfranz a "z:\9_????.zpaq" c:\data\

### Create indexed multipart archive:    
zpaqfranz a "z:\a_???.zpaq" c:\data\ -index z:\a_000.zpaq

### Add folder, with encryption:         
zpaqfranz a z:\b.zpaq c:\nz\ -key mygoodpassword

### Add folder, maximum compress:        
zpaqfranz a z:\c.zpaq c:\nz\ -m5

### Store the filelist VFILE:            
zpaqfranz a z:\d.zpaq c:\nz\ -filelist

### Add WITHOUT CRC-32/hash (like 715):  
zpaqfranz a z:\e.zpaq c:\nz\ -crc32