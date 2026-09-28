_robocopy /mir, or rsync -a --delete, but to many destinations at once. Dry run by default, because we like you._

## Sintesi rapida
`r` mirrors a master folder to one or more slave (destination) folders. It enforces XLS, and ignores .zfs and ADS by default. Dry run unless `-kill`.

## Uso poweruser
- `-kill` wet run (default: dry run)
- `-space` do not exit if not enough space is reported
- `-ssd` one thread for each folder
- `-verify` after the copy, quick check (only filename and size)
- `-checksum` heavy (hash) test of equality (suggested: `-xxh3`)
- `-xls` do not enforce the backup of XLS/PPT
- `-715` work as 7.15 (with .zfs and ADS); `-forcezfs` include .zfs
- `-append` only append data (risky, to be used with zpaq archives)
- `-zero` fill every output file with zeros (debug)
- `-verbose` internal timings
- `-buffer X` input buffer of X bytes (default: 1MB)
- `-pakka` check-before-touch (faster for big trees over LAN)
- `-big` (Windows) special function for big files over LAN
- `-bandwidth X` limit the write rate to X
- `-minsize`, `-only`... the usual [file selection](Voodoo-File-selection)

## Lo spiegone
Dispatched to `robocopy()`. The help marks `-append` as risky, to be used with zpaq archives (files that only grow at the end).

## Esempi dal mondo reale
Mirror d0 into d1, d2, d3 (dry run, then wet run)
```
zpaqfranz r c:\d0 k:\d1 j:\d2 p:\d3
zpaqfranz r c:\d0 k:\d1 j:\d2 p:\d3 -kill
```
With hash verify
```
zpaqfranz r c:\d0 k:\d1 j:\d2 p:\d3 -kill -verify -checksum -xxh3
```
Append mode (zpaq archives)
```
zpaqfranz r c:\d0 z:\backup_%day -append -kill
```
Over LAN, then limited to 100 MB/s
```
zpaqfranz r c:\d0 \\nas\d1 -kill -verbose -pakka
zpaqfranz r c:\d0 k:\d1 -kill -bandwidth 100M
```
