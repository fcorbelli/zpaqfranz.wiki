_Is Thunderbird still holding the INBOX? Better to know before the backup._

## Sintesi rapida
`isopen` checks if a file is open (by other software) and can run a script.

## Uso poweruser
- `-exec_ok script` runs the script (see the scripting switches of [a](Command-a-add-(Add-or-append-files-to-archive)))
- Not in the builds made with `-DOPEN`.

## Lo spiegone
Dispatched as command `!` to `isopen()` (inside `#ifdef ZPAQFULL`).

## Esempi dal mondo reale
Check if Thunderbird is running, and kill it
```
zpaqfranz isopen c:\pippo\INBOX -exec_ok killthunderbird.bat
```
