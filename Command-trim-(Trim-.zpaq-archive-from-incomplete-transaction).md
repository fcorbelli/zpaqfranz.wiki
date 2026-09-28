_An interrupted add leaves a tail of garbage. trim cuts it. Dry run first, of course._

## Sintesi rapida
`trim` removes the incomplete transaction(s) at the end of a .zpaq file. Dry run by default.

## Uso poweruser
- `-kill` do a 'wet' (effective) in-place run
- `-to tiny.zpaq` trim into another file (safer)
- `-verify` check the copy before trimming

## Lo spiegone
Dispatched as command `4` to `trim()`. Note: `a` normally does an "autotrim" of an incomplete transaction by itself (disabled with `-notrim`); `a -append` on BSD/macOS instead refuses an archive with a tail: trim it first.

## Esempi dal mondo reale
Trim a file (dry run), then IN PLACE (wet run)
```
zpaqfranz trim z:\1.zpaq
zpaqfranz trim z:\1.zpaq -kill
```
Trim into another file, with verify
```
zpaqfranz trim z:\1.zpaq -to d:\small.zpaq -verify
```
Trim a NON encrypted multipart
```
zpaqfranz trim z:\uno_???? -kill
```
