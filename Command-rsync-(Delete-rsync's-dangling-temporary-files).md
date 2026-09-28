A special function to purge temporary rsync files.
_An interrupted rsync leaves hidden temporary files around. They take space, forever. Not anymore._

## Quick summary
`rsync` deletes the dangling temporary files of rsync. Dry run by default.

## Power user usage
- `-kill` wet run (default: dry run)

## Lo spiegone
Dispatched as command `3` to `purgersync()`.

## Real-world examples
Purge temporary files (dry run, then WET run)
```
zpaqfranz rsync \\nas\thebackup
zpaqfranz rsync \\nas\thebackup -kill
```
