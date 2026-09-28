A special function to purge temporary rsync files.
_An interrupted rsync leaves hidden temporary files around. They take space, forever. Not anymore._

## Sintesi rapida
`rsync` deletes the dangling temporary files of rsync. Dry run by default.

## Uso poweruser
- `-kill` wet run (default: dry run)

## Lo spiegone
Dispatched as command `3` to `purgersync()`.

## Esempi dal mondo reale
Purge temporary files (dry run, then WET run)
```
zpaqfranz rsync \\nas\thebackup
zpaqfranz rsync \\nas\thebackup -kill
```
