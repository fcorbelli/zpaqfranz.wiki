_Which one is the last piece of the multipart? For scripts that do not want to guess._

## Quick summary
`last` gets the last filename of a multipart archive, usually for scripting. Backups use 8 (eight) `?` in the filename.

## Power user usage
- Output is "pakka" style (terse), ready for a script.

## Lo spiegone
Dispatched as command `L` to `last()`; `flagpakka` is set automatically.

## Real-world examples
Get the last part name of a [backup](Command-backup-(Backup-with-hardened-multipart))
```
zpaqfranz last z:\prova_????????
```
