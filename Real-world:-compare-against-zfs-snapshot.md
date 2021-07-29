Zfs snapshots are a great mechanism for 
1. creating recovery points
2. making replicas
3. making backups

Let's examine the differences of zpaqfranz, or rather how it can be used in integration.

### recovery points  
_It is a functionality that can be emulated via much more complex software, like hb (hashbackup) for example, mounting a "fake" filesystem to read the data_  
_zpaqfranz cannot do this kind of "fake" filesystem, but it is possible to use a GUI (for example... my own PAKKA for Windows or Bandizip) to restore everything @ a specific version_
![Pakka example](https://www.francocorbelli.it/zpaqfranz/pakka0.jpg)

### replicas  
_zpaqfranz can make replicas (a-la robocopy or rsync) via the command r (... robocopy!) with one master folder and multiple slave dirs, forcing .XLS copy, with optional verify, even "hard" (by hash)_  
_Of course zfs replica are much faster, but can occur ONLY on a zfs target: instead zpaqfranz r (robocopy, rsync etc) works with Linux-NAS destination_

### backups  
_zfs can be used to make a zfs send-into-a-file, differential and incremental, but there is a big issue._  
**_but restoring is a nightmare_  **
_in fact restoring a big zfs backup can require hours and hours and terabytes of free disk space, because first you zfs "receive" the main backup, then apply one or more diff/inc backups, then you can restore say the single /etc/rc.conf you want_

With zpaqfranz you can extract a entire version (snapshot), some files, or just one.  
And, if you are lazy just like me, with a GUI  
![Pakka example](https://www.francocorbelli.it/zpaqfranz/pakka1.jpg)

### zfs snapshot are difficult to manage, especially in a emergency  
It is not easy at all to restore a complex multi-layered zfs snapshots backups on a different system (example a FreeBSD backup on Windows).  
In the event of an emergency it is practically certain to have a Windows machine (even a notebook) rather than a server with very large free disk space (for restoring snapshots), with the same version of zfs and, ideally, also the same version of operating system (interoperability is not always trivial)  
This is not a problem for zpaqfranz: you can restore the data of a UNIX system on a Windows machine without any particular problems.  
There are also specific functions and switches (e.g. -utf, fix255) that extract data even if the target filesystem (let's say NTFS) has greater limitations than the starting one (let's say zfs)

### zfs snapshot needs to be consolidated
_After some times, using for example zfsSnap or whatever, you will get hundreds/thousands of snapshot, each one take space and takes time (slowing the system, much more with spinning drives), and they are very delicate, in the sense that it happens to have to delete them all for reasons of space, speed, and complexity_  
With zpaqfranz you get a single file (when not using multipart archive) with a thousand of version that does not slow down you fileserver.  
Every now and than (example: 1 or 2 years) you will rename the archive (say mybackup.zpaq to mybackup_2021.zpaq) and you do not need to do anything.  
On the next round your script will start a brand new mybackup.zpaq, and you can put offline the mybackup_2021.zpaq (for consultation)

# short version: use zfs snapshot PLUS zpaqfranz archives. The first for "online" history (let's say 30-day-long with rotation), the second for retaining backups "forever" on a different media (NAS, cloud backup, different internal drive. Maybe NAS+cloud backup+different drive)