_How big is it? How much space is left? The quick-and-dirty check of rsynced folders._

## Sintesi rapida
`s` (size) gives the cumulative size of N directories, and the free space (an estimate on *nix). Everything containing .zfs and :$DATA (Windows ADS) is ignored by default.

## Uso poweruser
- `-ssd` multithreaded (warning for single spinning drives)
- `-minsize X` show a warning if the free space is < X
- `-715` work as 7.15 (with .zfs and ADS); `-forcezfs` include .zfs
- `-home` show 1-level cumulative size, with [oldest]-[newest] file date
- `-ignore` do not show file errors (ex. ERROR_ACCESS_DENIED)
- `-verbose` with `-home`, also show oldest/newest filename and full timestamp

## Lo spiegone
Dispatched to `dircompare(true,false)`: it is the same engine of [c](Command-c-(Compare-one-master-dir-against-one-or-more-slave-dir(s))), in "size only" mode.

## Esempi dal mondo reale
Cumulative size (no .zfs/ADS), then multithreaded
```
zpaqfranz s r:\vbox s:\uno
zpaqfranz s r:\vbox s:\uno -ssd
```
(Kind of) size of c:\users
```
zpaqfranz s c:\users -home -ssd -ignore
```
Find 'cold' (unused) folders
```
zpaqfranz s c:\users -home -verbose
```
