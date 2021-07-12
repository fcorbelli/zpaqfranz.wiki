New command p (paranoid test)
Test the archive content in a very paranoid fashion.
The ZPAQ reference decompressor is used to extract 
the various blocks in RAM and check them.
In other words, do not use the 7.15 algorithm to decompress,
but that of unzpaq, so as to avoid the risk of 'silent' bugs.
Essentially it is similar to extracting 
the entire archive into a temporary folder. 
The amount of RAM can quickly become unmanageable.
Doesn't support multifile _ ????. 
Shows an estimate of the RAM used (not very precise) during the operation.
For each file will output the SHA1 of the virtually extracted one.
It is normally used in combination with add() -checksum, 
which stores the SHA1 codes, to make a comparison.
It warns on Win32 systems (with RAM limits) and refuses to run on ESXi.
-verify next level of paranoia: check SHA1 against a re-read from filesystem. 
Essentially it is equivalent to extracting the contents 
of the archive in a temporary folder, 
and then checking that the SHA1 codes correspond 
to those present in the initial folder and that, 
finally, they are the same ones stored in the archive 
(if you use -checksum during the add() to store SHA1).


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


New command s (size)
Return cumulative size of N directory, 
and an estimate of the free space on its filesystem.
Everything containing .zfs in filename will be ignored,
as :$DATA (Windows's ACL)
It is used for a quick check of synchronized folders: 
there is no easy way, in UNIX / Linux, to immediately 
know how big a folder with subfolders is.
Similarly it is not easy, on UNIX / Linux, 
to have an idea at least indicative of the free space on devices.
-all N concurrent threads will be created, each scan a slave dir.
It is used to operate in parallel on different devices, minimizing the scan time
(example: slaves on different NAS).


New command sha1 (hashes)
Calculate SHA1 (or other hashes/checksums) of files/directories, 
candidate duplicates, and cumulative GLOBAL SHA256 (hash of hashes).
If two directories have the same GLOBAL hash they are ==
-xxhash very fast hash algorithm (XXH3)
-crc32  very fast checksum 
-crc32c very fast hardware-accelerated CRC-32c
-sha256 slow but very reliable
In future maybe even a combo myhash and Whirlpool.
-all make N thread (do not use with spinning HDDs, but SSDs and NVMes)
to calculate very fast (on my PC up to 23GB/s)
-kill show the files to be deleted to manually deduplicate
(yes, it is used by redirection to a script)
-checksum get a 1-level checksum, useful for comparing 
hierarchically organized folders.
-summary show only GLOBAL (fast manual compare of directories)
-forcezfs force .zfs path (DEFAULT: skip)

New command dir (dir)
If there's one thing I hate about UNIX and Linux in general 
it's the ls command, because it do not show the cumulative filesize (!)
as the Windows' dir.
How big is folder c:\z, with subdirs?
zpaqfranz dir c:\z /s -n 1 
zpaqfranz dir c:\z /s |tail -2
This is a kind of mini clone, to be used with a shell alias for convenience.
Main switch are /s, /os, /on, /a, -n X like tail -n
What is the largest file in the c:\z directory
(recursively)?
zpaqfranz dir c:\z /s /os 
10 biggest file in c:\z?
zpaqfranz dir c:\z /s /os -n 10
Can also find duplicate files (-crc32 or -crc32c)
just about like rar a -oi3:1 -r dummy s:\
100 biggest duplicate files in c:\z?
zpaqfranz dir c:\z /s -crc32 -n 100


New command i (info)
Show the versions of a ZPAQ, just like (for zpaqfranz) l -all -comment
with size (and comments, if any)
zpaqfranz i z:\1.zpaq


New command utf (deal with strange filenames)
Check (or sanitize) paths with non-latin chars and/or
>260 length
-dirlength X (set the 'fix')
-filelength Y 
-utf (sanitize filename)
-fix255 (sanitize file length and filecase)
-fixeml (sanitize .eml filenames)
-kill (do the fix=> convert to latin)


New command f (fill, or wipe)
Fill (wipe) almost all disk space and check that data is well
written, in chunks of 500MB (pseudorandum), onto the new
ztempdir folder
Two use: wipe (clear) the space with uncompressible data,
check if disk-controller-system-RAM is working fine
-verbose show write speed (useful to check speed consistency)
-kill delete (after run) the temporary filename


New command k (kill, risky!)
kill (delete) all files and directories that arent in archive.
remove the excess files
example:
zpaqfranz a z:\1.zpaq c:\z
zpaqfranz x z:\1.zpaq c:\z -to z:\knb
... something happens in z:\knb and we want to turn back to archive ...
... WITHOUT delete everything and extract again ...
zpaqfranz x z:\1.zpaq c:\z -to z:\knb -force
zpaqfranz k z:\1.zpaq c:\z -to z:\knb

New command r (robocopy)
r d0 d1 d2... Mirror d0 in d1,d2... just like robocopy /mir
-kill     wet run (default: dry-run
-all      run one thread for folder
-verify   after copy quick check if OK
-checksum heavy (hash) check -xxhash...

New command d (deduplicate)
d d0      Deduplicate folder d0 WITHOUT ASKING!
-force    Wet run (default: dry-run)
-sha256   use sha256 instead of XXH3 for detection
-verbose  Show duplicated files


New command/switches 
During the automated executions, scripts can be launched 
to send warnings (e.g. failure or OK)
Instead of checking the resulting code in a script, 
it runs a script or program directly
-exec_ok fo.bat After OK launch fo.bat
-exec_error kz  After NOT OK launch kz

New commands / switches for help
help           long help
-h             long help
-he            show examples
-diff          differences against 7.15

Various switches
-715            Works just about like v7.15
-summary        Retained for compatibility but changed: if >0 => show only summary
-noeta          do not show ETA (for scripts)
-pakka          concise new style output (10% updating)
-verbose        not so concise :)
-zfs            Skip path including .zfs (for ZFS snapshots)
-forcezfs       Force paths including .zfs (win on -zfs)
-noqnap         Skip path including @Recently-Snapshot and @Recycle
-forcewindows   Take ACL and System Volume Information (default: NO on zpaqfranz)
-xls            Do NOT always force XLS to be added
-nopath         Do not store path
-nosort         Do not sort file when adding or listing
-find X         Search for X in full filename (ex. list)
-replace    Y   Replace X with Y in full filename (ex. list)
-n          X   Only print last X lines in dir (like tail)/first X (list)
-limit      X   (like -n)
-minsize    X   Skip files by length (add(), list(), dir())
-maxsize    X   Skip files by length (add(), list(), dir())
-filelength X   Utf command: find file with length>X, extract maxfilelen
-dirlength  X   Utf command: find dirs with length>X, extract maxdirlen
-comment foo    Add/find ASCII comment string to versions
-vss            Do a VSS for drive C: (Windows with administrative rights)
-crc32c         Use CRC32c
-crc32          Use CRC32
-xxhash         Use XXH3
-sha256         Use SHA256
-exec_ok fo.bat After OK launch fo.bat
-exec_error kz  After NOT OK launch kz
-kill           Show 'script-ready' log of dup files
-kill           In extraction write 0-bytes file instead of data
-utf            Remove non-utf8 chars
-utf8           Like -utf
-fix255         Shrink total file length and case collisions (NTFS)
-fixeml         Heuristically compress .eml filenames (Fwd Fwd Fwd =>Fwd)
-flat           Everything in single path (emergency extract of strange files)
-debug          Show lot of infos (superverbose)