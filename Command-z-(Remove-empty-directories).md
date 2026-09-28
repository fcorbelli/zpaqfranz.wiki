_Folders with nothing inside (well, maybe a Thumbs.db). Gone._

## Sintesi rapida
`z` removes empty directories (and zero length ones) in d0...dK folders. Conservative (ex. hidden Thumbs.db). Dry run by default.

## Uso poweruser
- `-kill` do a wet run (default: dry run)
- `-verbose` show infos
- `-longpath` (Windows) names longer than 255

## Lo spiegone
Dispatched to `zero()`.

## Esempi dal mondo reale
Delete empty dirs in d0, d1 (dry run, then WET run)
```
zpaqfranz z c:\d0 k:\d1
zpaqfranz z c:\d0 k:\d1 -kill -longpath
```
