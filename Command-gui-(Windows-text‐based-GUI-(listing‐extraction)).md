_Yes, "gui". No, there is no Graphic. It is a text UI, and it works on *nix too, despite the title of this page._

## Sintesi rapida
`tui` (alias `gui`) opens a text-based interface on an archive, for listing and extraction. Press `?` to get all the commands.

## Uso poweruser
- `tui` and `gui` are the same command.
- Not in the ANCIENT builds (`-DANCIENT`).
- Dates are shown in local time, like `l`; with `-utc` in UTC (65.5).
- If stdin is not a terminal (ex. `</dev/null`) it exits at once (65.5, before it looped forever).

## Lo spiegone
Dispatched as command `T` to `tui()`. Folders that are not stored in the archive but only rebuilt from the paths have no date: they are shown with a blank date (65.5, before "0000-00-00 00:00:01").

## Esempi dal mondo reale
Launch the TUI
```
zpaqfranz tui z:\okane.zpaq
```
The same, with the alias
```
zpaqfranz gui z:\okane.zpaq
```
