_How many versions are in there? When? How big? Ask i._

## Sintesi rapida
`i` (info) directly shows the versions in the archive, with size and comments.

## Uso poweruser
- `-comment` shows the comments (if any)
- `-stat` counts 'weird' files and shows the uncompressed size (slow)
- `-range` selects the versions (ex. `-range 153`, `-range ::5` = last 5)

## Lo spiegone
Dispatched to `info()`. With `-stat` it is also a quick way to find the files that were added with a WARN/ERROR (size different from the expected one, zero bytes read), see [a](Command-a-add-(Add-or-append-files-to-archive)).

## Esempi dal mondo reale
Show versions info
```
zpaqfranz i z:\1.zpaq
```
Count 'not good filenames'
```
zpaqfranz i z:\1.zpaq -stat
```
Show version comments
```
zpaqfranz i z:\1.zpaq -comment
```
Show version 153, then the last 5 versions
```
zpaqfranz i z:\1.zpaq -range 153
zpaqfranz i z:\1.zpaq -range ::5
```
