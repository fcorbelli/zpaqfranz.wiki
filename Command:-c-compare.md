New command c (compare dirs)
Compare a 'master' directory (d0) against N 'slaves' (d1, d2, dN).
In the world of professional archiving it is normal to have a source (master) 
directory copied, with different mechanisms, to multiple destination (slave)
directories (as is known directory can have ubiquitous meaning for *nix systems).
Usually some of these folders will be (*nix) NFS or SMB mountpoints, 
where you copy with rsync, zfs-replica, robocopy (Windows) etc.
Or, in the case of zpaqfranz or 7z or rar,
by extracting a full backup inside a temporary folder.
How can you be sure that all the master files are in the slaves, 
and that there are no more files in the slaves than the master?
Especially with the use of utf8 names 
(non-Latin, often incompatible between UNIX-zfs and Linux-ext4) 
and path lengths> 260 (for NTFS)?
And if you have some zfs' snapshot in the path?
zpaqfranz c c:\z z:\z r:\z
In this example the 'master' (or source) dir is c:\z, 
and the slaves are z:\z and r:\z
Without further options, the control is done on the file name and size, 
not on the content, and is essentially designed for copies 
on NAS and similar devices (quick, but not 100% sure).
-all N concurrent threads will be created, each scan a slave dir.
It is used to operate in parallel comparing an original folder with 
multiple copies on different devices, minimizing the scan time
-verify will run a hash check: it has the function of diff -qr
and can use -all more threads (1 for cores or -t K to limit)
