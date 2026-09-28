_That folder that Explorer refuses to delete. You know which one._

## Sintesi rapida
**Windows only.** `rd` deletes hard-to-remove folders (like `rd /s` or `rm -r`): paths longer than 255, names ending with a dot or a space, read-only files. Dry run by default.

## Uso poweruser
- `-kill` wet run (default: dry run)
- `-force` remove the folder even if non-zero files are present
- `-space` do not check if writeable (ex. 0 bytes free)
- `-verbose` show every object that could not be deleted
- `-longpath` is NOT needed
- Junctions/symlinks are removed, never followed
- Not in the builds made with `-DOPEN`.

## Lo spiegone
Dispatched as command `7` to `rd()` (inside `#ifdef ZPAQFULL`; the command itself is recognized only in `#if defined(_WIN32)`).

## Esempi dal mondo reale
Remove the folder z:\kajo
```
zpaqfranz rd z:\kajo -force -kill -space
```
