_The archive under the microscope._

## Sintesi rapida
`dump` displays technical information about an archive, including its compatibility level: `60+` = zpaqfranz from v60 (~jul 2024), `<60` = zpaqfranz up to v59.x, `715` = standard zpaq 7.15 (or zpaqfranz -715).

## Uso poweruser
- `-summary` brief
- `-verbose` useful infos
- `-all` a bit deeper
- It may fail with large archives.

## Lo spiegone
Dispatched as command `D` to `dump()`.

## Esempi dal mondo reale
Default, more, brief, everything
```
zpaqfranz dump z:\kajo.zpaq
zpaqfranz dump z:\kajo.zpaq -verbose
zpaqfranz dump z:\kajo.zpaq -summary
zpaqfranz dump z:\kajo.zpaq -all
```
