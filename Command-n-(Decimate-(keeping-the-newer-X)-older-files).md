_Too many dumps in the folder? Keep the newest N, say goodbye to the others._

## Sintesi rapida
`n` (decimatioN) keeps `-n X` files in a folder (NO recursive scan) and deletes all the others. At least one `*` must be used to filter. Dry run by default.

## Uso poweruser
- `-kill` do a wet run (default: dry run)
- `-exec p.bat` instead of deleting, launch p.bat with the file as parameter
- `/od` order by date (default), `/on` order by name
- `-verbose` show infos
- `-force` continue even if more than 50 files are found
- Not in the builds made with `-DOPEN`.

## Lo spiegone
Dispatched to `decimation()` (inside `#ifdef ZPAQFULL`). It goes well with `a -freeze ... -maxsize ...`, which parks the archives that became too big into a folder.

## Esempi dal mondo reale
Keep the 10 newest .txt files in z:\1\
```
zpaqfranz n z:\1\*.txt -n 10 -kill
```
Keep 20 dumps, ordered by name
```
zpaqfranz n z:\1\dumpy_*.sql -n 20 -kill -force /on
```
Check the last file with ugo.bat
```
zpaqfranz n z:\1\*.txt -kill -exec ugo.bat
```
