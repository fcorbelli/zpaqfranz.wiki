Add two folders to archive:          a z:\1.zpaq c:\data\* d:\pippo\*
Add folder, storing full hash SHA1:  a z:\2.zpaq c:\nz\ -checksum
Add folder, then verification:       a z:\3.zpaq c:\nz\ -test
Add two files:                       a z:\4.zpaq.zpaq c:\vecchio.sql r:\1.txt
Add as zpaq 7.15 (no checksum):      a z:\5.zpaq c:\audio -715
Add and mark version:                a z:\6.zpaq c:\data\* -comment first_copy
Add by a VSS (Windows admin):        a z:\7.zpaq c:\users\utente\* -vss
Add folder with timestamping (zfs):  a z:\8.zpaq c:\data\* -timestamp 2021-12-30_01:03:04
Create multipart archive:            a "z:\9_????.zpaq" c:\data\
Create indexed multipart archive:    a "z:\a_???.zpaq" c:\data\ -index z:\a_000.zpaq
Add folder, with encryption:         a z:\b.zpaq c:\nz\ -key mygoodpassword
Add folder, maximum compress:        a z:\c.zpaq c:\nz\ -m5
Store the filelist VFILE:            a z:\d.zpaq c:\nz\ -filelist
Add WITHOUT CRC-32/hash (like 715):  a z:\e.zpaq c:\nz\ -crc32