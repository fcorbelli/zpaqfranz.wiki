_Hashes of everything, duplicates, and a GLOBAL hash to compare whole folders in one look._

## Sintesi rapida
`sum` calculates the hash/checksum of files and folders, finds duplicates, and gives a cumulative GLOBAL SHA256 (two folders with the same GLOBAL SHA256 are equal).
Default `-sha1` | faster `-blake3` | fastest `-xxh3` | safer `-sha256`. For an md5sum/sha1sum-like output use [hash](Command-hash).

## Uso poweruser
- `-ssd` N threads (SSD/NVMe, not spinning drives); `-mm` memory mapped files
- `-kill` show the files to be deleted to manually deduplicate; `-kill -force` deduplicate without asking anything!
- `-home` 1-level checksum; `-summary` only GLOBAL
- `-rename` rename all files with the hash
- `-forcezfs` include .zfs (default: skip); `-715` work as 7.15
- `-checktxt kaj` check MD5 against the kaj file (rsync/rclone)
- `-hashdeep` hashdeep-compatible output (into a mandatory `-out`)
- `-out` save the hashes to an .sfv-style file, to be checked later with [versum](Command-versum-(Hashdeep‐like-double-check-of-hashes))
- `-zeta`, `-zetaenc` the ZETA (encrypted) hash
- `-last` only the last file; `-norecursion` no recursion

## Lo spiegone
Dispatched as command `1` to `summa()`. `sha1` is retained as an alias for historical reasons (7.15 uses SHA-1 only). Any hash switch of zpaqfranz can be used (`-crc32c`, `-md5`, `-xxh3`, `-blake3`, `-sha256`, `-sha3`...).

## Esempi dal mondo reale
SHA-1 of all files (and duplicates), then multithread with summary only
```
zpaqfranz sum z:\knb
zpaqfranz sum z:\knb -ssd -summary
```
Duplicated files with SHA-256, minimum size 1000000
```
zpaqfranz sum z:\knb -kill -sha256
zpaqfranz sum z:\knb -kill -ssd -minsize 1000000
```
hashdeep-compatible, multithread
```
zpaqfranz sum *.jpg *.cpp -md5 -hashdeep -ssd -out z:\thehash.txt
```
Silently create an SFV-style file, then verify it
```
zpaqfranz sum c:\nz -ssd -xxh3 -out Z:\pippo.txt -silent
zpaqfranz versum Z:\pippo.txt -ssd
```
