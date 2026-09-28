_A backup you never tested is a hope, not a backup._

## Sintesi rapida
`testbackup` checks a multipart-managed [backup](Command-backup-(Backup-with-hardened-multipart)).

## Uso poweruser
- `-to path` path to the .zpaq chunks (if different)
- `-verify` read from the filesystem and recompute hashes
- `-ssd` multithread (SSDs, not spinning drives)
- `-paranoid` compare index vs chunks (requires the password if encrypted)
- `-verbose` show more things
- `-find` / `-replace` change something in filenames
- `-checktxt f1` load an md5sum-like text file to compare against the index
- `-index X` get index (and .pid) files in the X folder (for WORM drives)
- `-range` check from a chunk (ex. `-range 10:`)

## Lo spiegone
Dispatched as command `_` to `testbackup()`.

## Esempi dal mondo reale
Quick check of a local backup
```
zpaqfranz testbackup foo.zpaq
```
Multipart in a different path, MD5 full test, multithread
```
zpaqfranz testbackup foo.zpaq -to \\franzk\z\ -verify -ssd
```
Check from chunk 10 until the last
```
zpaqfranz testbackup foo.zpaq -range 10: -verify
```
Test the index with password
```
zpaqfranz testbackup foo.zpaq -paranoid -key pippo
```
Index in c:\temp
```
zpaqfranz testbackup z:\prova.zpaq -index c:\temp -paranoid
```
