zpaqfranz have some integrated help (a lot, in fact)  
_Yep, a man-page does exists too on *nix, but almost no-one read it_  

Running without parameters give a brief list of all commands and main switches.  
_Can be somewhat different from Windows/*Nix_

```
zpaqfranz v60.7f-JIT-GUI-L,HW BLAKE3,SHA1/2,SFX64 v55.1,(2024-09-08)
Usage: zpaqfranz command archive.zpaq files|directories -switches
       double quote for multipart archive name => "test_???.zpaq"

  a: Append files     | x: Extract            |   t: Test
  l: List             | v: Verify on FS       |   i: Info
  w: Chunked extract  | p: Paranoid verify    | sum: File hashing
sfx: Create Win SFX   | g: Win C: image       | gui: 'Almost' GUI

   -to out...: Prefix  files to out   -until N: Rollback to ver.N
     -all [N]: All versions N digit     -key X: Archive  password
        -test: Run additional tests     -force: Always  overwrite
          -mN: 0..5= faster..better      -kill: Destructive    ON

More help: zpaqfranz h  Extended help: zpaqfranz h h HW SHA1/2 ON
Get newer Win version (Internet)  :    zpaqfranz update -force
```
### Getting more
```
zpaqfranz -h
zpaqfranz h
zpaqfranz -?
zpaqfranz ?
zpaqfranz help
zpaqfranz -help
zpaqfranz --help
```

```
              Swiss army knife for backup and disaster recovery
     Like 7z or RAR on steroids,with deduplicated "snapshots" (versions)
     Conceptually similar to Mac time machine, but much more efficiently
     Keeps backup always-to-always, no need to ever prune (CryptoLocker)
     Easily handles millions of files and TBs of data, non-latin support
     Cloud backups with full encryption, minimal data transfer/bandwidth
     Data integrity check CRC32+XXHASH|SHA-1|SHA-2|SHA-3|MD5|XXH3|BLAKE3
     Thorough data verification, multithread support (real world 1GB+/s)
     Particularly suitable for minimal space storage of virtual machines
     Specific zfs handling functions,full multiplatform interoperability
     Windows, FreeBSD, OpenBSD, Linux, MacOS, Solaris, OmniOS and others
WWW: https://sourceforge.net/projects/zpaqfranz

              Fiducia pecuniam amisi, diffidentia vero servavi

     HW SHA1/2 acceleration will be autodetected;  manual -hw to enforce
     for CPUs AMD Zen+ | Intel core gen (mobile) 10+th / (desktop) 11+th

Extended help:   zpaqfranz h h                ALL IN:   zpaqfranz h full
```

### ALL IN help:  zpaqfranz h full
### Extended:  zpaqfranz h h, then you can ask for a single help 
```
zpaqfranz v58.2a-JIT-GUI-L,HW BLAKE3,SHA1/2,SFX64 v55.1,(2023-03-21)
Get help for one command with zpaqfranz h something
    zpaqfranz   h a   => ask help and examples for command 'a'
    zpaqfranz -he a   => ask examples for command 'a'
 
1on1       Delete folder2's files with same name/hash of folder1
a          Add or append files to archive
autotest   Autotest for hidden errors after compiling from source
b          CPU benchmark, speed index in (yes!) franzomips
c          Compare one master dir against one or more slave dir(s)
cp         Friendly file copy with ETA (resumable)
d          Deduplicate files inside a single folder WITHOUT MERCY
dir        A better dir (yes, Windows' dir)
dirsize    Show cumulative folder(s) size
e          Extract file(s) on current folder
f          Free disk space fill (=reliability test) or wipe (privacy)
find       Search file(s) with wildcards
g          Windows C: archiver from a shell without admin rights
gui        Windows text-based GUI (listing-extraction)
i          File (archive) information
isopen     Check if a file isopen (by other software)
k          Kill (delete) everything not in archive (RISKY!)
l          List file(s)
m          Merge (consolidate) multipart archive into one
n          Decimate (keeping the newer X) older files
p          Paranoid test (slow, lot of RAM needed)
password   Change/remove password of single archive (no multipart)
pause      Halt script execution until time or keypress
q          Windows archive of C: with VSS
r          Robocopy one master to multiple slave folders
rd         Remove hard-to-delete Windows' folder (ex. path too long)
rsync      Delete rsync's dangling temporary files
s          Get dir(s) size, return free disk space
sfx        Create SFX module (with encryption support)
sum        Calc hash/checksums, find duplicated files
t          Test archive integrity
trim       Trim .zpaq archive from incomplete transaction
utf        Convert filenames to latin, fix too long filenames etc
v          Verify archive (against filesystem)
versum     Hashdeep-like double check of hashes
w          Chunked extraction/test of very big files
x          Extract file(s)
z          Remove empty directories
franz      Advanced switches
main       Most used switches
normal     Usual switches
voodoo     Nerd's switches
```

### For example
```
zpaqfranz h a
```
_will show the help for the a (add) command_
```
zpaqfranz h voodoo
```
_will show the help for the voodoo switches_


### Same thing for embedded examples, without parameter
```
zpaqfranz -he
zpaqfranz -helpe
zpaqfranz -examples
zpaqfranz -example
```
### Or with one
```
zpaqfranz -examples l
```
_examples for the l (list) command_
