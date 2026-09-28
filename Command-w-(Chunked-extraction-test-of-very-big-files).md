_A 2 TB archive, 64 GB of RAM, a spinning drive. w cuts the problem in slices._

## Sintesi rapida
`w` does a chunked extraction/test: in chunks, on disk or on a 'ramdisk' (RAM). The output `-to` folder MUST BE EMPTY.

## Uso poweruser
- `-maxsize X` max size of a chunk
- `-ramdisk` use RAM batches; oversized files are split into sequential RAM windows
- `-frugal` use as little RAM as possible (default: 75% of free RAM)
- `-ssd` multithread writing from the ramdisk
- `-test` do not write on media
- `-verbose` useful infos
- `-checksum` CRC-32 / hashes test
- `-verify` 'check-against-filesystem'
- `-paranoid` extract to filesystem, then delete if OK (needs `-verify`)
- `-longpath` (Windows) filenames longer than 255

## Lo spiegone
Dispatched to `extractw()`.

## Esempi dal mondo reale
Extract to a spinning drive
```
zpaqfranz w z:\1.zpaq -to p:\muz7\ -ramdisk -longpath
```
Paranoid check, max chunk size 1000000000
```
zpaqfranz w z:\1.zpaq -to z:\muz7\ -paranoid -verify -maxsize 1000000000
```
Test in RAM (no disk write, multithread)
```
zpaqfranz w z:\1.zpaq -ramdisk -test -checksum -ssd -frugal
```
