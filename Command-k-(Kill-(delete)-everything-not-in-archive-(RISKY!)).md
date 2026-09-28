_RISKY. It deletes things. Read twice, run once._

## Sintesi rapida
`k` (kill) deletes all the files and directories, in the `-to` folder, that are NOT in the archive. Use case: you extracted an archive, something changed in the output folder, and you want to go back WITHOUT deleting everything and extracting again (maybe it is huge).

## Uso poweruser
- `-to folder` is **mandatory** (65.5: without it, error and exit code 2; before it crashed).
- A confirmation (captcha) is asked before deleting.
- A folder that cannot be deleted (permissions, mount point, immutable) gives a yellow warning, the others are deleted anyway, and the final result is FAILED with exit code 2 (65.5: before it looped forever at 100% CPU).
- Files that cannot be deleted: exit code 1 (unchanged).

## Lo spiegone
Dispatched to `kill()`. Folders are deleted children first; the passes are repeated only while a pass deletes at least one folder, so an undeletable folder cannot block the command.

## Esempi dal mondo reale
Create an archive, extract it into z:\knb
```
zpaqfranz a z:\1.zpaq c:\z
zpaqfranz x z:\1.zpaq c:\z -to z:\knb
```
...something changes in z:\knb and we want to turn back, without extracting everything again
```
zpaqfranz k z:\1.zpaq c:\z -to z:\knb
```
