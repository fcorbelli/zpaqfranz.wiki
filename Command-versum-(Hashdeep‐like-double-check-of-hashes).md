_Restored on another OS, another filesystem, another continent. Is it really the same? versum double-checks._

## Sintesi rapida
`versum` is a hashdeep-like double check, for 'remote' (heterogeneous) restores, ex. Unix => Windows. It checks a hash list (made by [sum](Command-sum-(Calc-hash-checksums,-find-duplicated-files)) `-out`, or by hashdeep) against the files.

## Uso poweruser
- `-ssd` multithread (SSDs, not spinning drives)
- `-find` / `-replace` change the source (original) folder to the destination (extracted) one
- `-to file.zpaq` test against the hashes stored in a .zpaq (MUST be the same algorithm: do not compare sha3 with xxhash64)
- `-hashdeep` the input file is in hashdeep format (default: zpaqfranz)
- `-checktxt` test against .md5 / _md5.txt files (with wildcards)
- `-fasttxt` test against _crc32.txt files; `-fasttxt -quick` the QUICK test

## Lo spiegone
Dispatched as command `|` to `versum()`. 65.5 fixed the `txt=` value printed in the ERROR lines when some files are missing (it was the hash of another file).

## Esempi dal mondo reale
The whole ZFS => Windows flow, from the integrated help
```
zfs snapshot tank/d@fc
zpaqfranz sum /tank/d/.zfs/snapshot/fc -forcezfs -ssd -xxhash -noeta -silent -out /tmp/hash_xx64.txt
hashdeep -c md5 -r /tank/d/.zfs/snapshot/fc >/tmp/hashdeep.txt
zpaqfranz a /tmp/thebak.zpaq /tank/d/.zfs/snapshot/fc /tmp/hash_xx64.txt /tmp/hashdeep.txt -to /tank/d
zfs destroy tank/d@fc
```
then, on Windows
```
zpaqfranz x thebak.zpaq -to z:\uno -longpath
zpaqfranz versum z:\uno\_tmp\hash_xx64.txt -ssd -find /tank/d/.zfs/snapshot/fc -replace z:\uno\_tank\d
zpaqfranz versum z:\uno\_tmp\hashdeep.txt -hashdeep -ssd -find /tank/d/.zfs/snapshot/fc -replace z:\uno\_tank\d
```
Compare the md5 / crc32 files with the .zpaq
```
zpaqfranz versum "*.zpaq" -checktxt
zpaqfranz versum "*.zpaq" -fasttxt
```
