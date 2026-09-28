_The "useful" data of C:, from a VSS snapshot. NOT a bare-metal backup, do not dream._

## Sintesi rapida
**Windows only, REQUIRES ADMIN RIGHTS.** `q` archives the useful data of the C: drive (no Windows system files and swapfile) from a Volume Shadow Copy. `cc` is an alias.

## Uso poweruser
- `-forcewindows` INCLUDE the Windows system folder (normally excluded)
- `-frugal` exclude Windows, Program Files, and Temp folders
- `-all` archive everything (except swapfile)
- `-to c:\path` custom snapshot folder (default `c:\franzsnap`); `%pcname%` is replaced by the computer name
- The snapshot folder MUST NOT exist and must be on C:
- The source is always C:/* (cannot be changed)
- Without admin rights in the shell, but with an administrator user: see [g](Command-g-(Windows-C-archiver-from-a-shell-without-admin-rights))

## Lo spiegone
`q` and `cc` set `flagvss`; the command is dispatched to `windowsc()` (only in `#ifdef _WIN32`). Note that the `-not` example of the integrated help uses the snapshot folder as prefix (`c:/franzsnap/dropbox`), not `c:/dropbox`.

## Esempi dal mondo reale
Default (no Windows, no recycle bin)
```
zpaqfranz q z:\1.zpaq
```
Everything, then with the alias cc
```
zpaqfranz q z:\1.zpaq -all
zpaqfranz cc z:\1.zpaq
```
Everything but C:\DROPBOX
```
zpaqfranz q z:\1.zpaq -all -not c:/franzsnap/dropbox
```
No Windows, no Program Files
```
zpaqfranz q z:\1.zpaq -frugal
```
Only C/C++ sources and headers
```
zpaqfranz q z:\1.zpaq -only *.c* -only *.h*
```
