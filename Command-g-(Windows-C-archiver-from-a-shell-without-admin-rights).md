_You are an administrator, but your shell is not "elevated". Windows loves this game. g plays it for you._

## Sintesi rapida
**Windows only.** `g` runs a [q](Command-q--(Windows-archive-of-C-with-VSS)) (archive of C: with VSS) when the user is in the administrator group, BUT the current shell does not have admin rights.

## Uso poweruser
- Same parameters as `q` (the archive name first).
- Not in the builds made with `-DOPEN`.
- `g` has NO entry in the integrated help (`zpaqfranz g` does not print anything specific): this page is the only documentation.

## Lo spiegone
`g` sets `flagvss` exactly as `q` does, and is dispatched to `adminrun()` (inside `#ifdef ZPAQFULL` and `#ifdef _WIN32`). Its `help_g()` text exists in the source but its registration in `help_map` is commented out.

## Esempi dal mondo reale
Archive C: (no C:\WINDOWS, no recycle bin) from a non-elevated shell
```
zpaqfranz g z:\1.zpaq
```
