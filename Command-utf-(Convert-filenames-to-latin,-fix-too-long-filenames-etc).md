_Filenames with emoji, 300 characters and PIPPO.txt next to pippo.txt. Fine on Linux, a nightmare on NTFS._

## Sintesi rapida
`utf` checks (or sanitizes) paths with non-latin characters, too long names and case collisions. Dry run by default.

## Uso poweruser
- `-kill` wet run (default: dry run)
- `-verbose` show what is running
- `-utf` sanitize filenames (strip non-latin)
- `-fix255` show / sanitize too long files and filecase collisions (pippo.txt PIPPO.txt)
- `-fixeml` sanitize .eml filenames (Fwd Fwd Fwd => Fwd)
- `-dirlength X`, `-filelength Y` set the 'fix' limits

## Lo spiegone
Dispatched as command `u` to `utf()`. On Linux every non-ASCII byte becomes `_` (deterministic). Two names that become the same are not overwritten (the rename is refused). 65.5 fixed a crash with a single UTF-8 folder. Known limit (not changed): with `-kill` the FILES are renamed only if there is at least one folder with a UTF-8 name.

## Esempi dal mondo reale
Check UTF filenames (dry run), then sanitize (wet run)
```
zpaqfranz utf z:\knb
zpaqfranz utf z:\knb -kill
```
