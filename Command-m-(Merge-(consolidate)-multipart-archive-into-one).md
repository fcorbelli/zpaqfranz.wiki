_Many pieces, one archive. Like `cat` or `copy /b`, but checked._

## Sintesi rapida
`m` (merge, consolidate) merges a split (multipart) archive into a single one, just like a concatenated `cat` or `copy /b`.

## Uso poweruser
- `-force` overwrite existing output
- `-space` ignore lack of free space
- `-verify` double-check (XXH3 hash test)

## Lo spiegone
Dispatched to `consolidate(archive)`. Do not confuse it with [consolidatebackup](Command-consolidatebackup-(Consolidate-multipart-backup)), which works on the hardened multipart of the `backup` command.

## Esempi dal mondo reale
Merge a multipart archive, with verification (note the double quotes)
```
zpaqfranz m "p:\test\prova_???" z:\cons.zpaq -verify
```
