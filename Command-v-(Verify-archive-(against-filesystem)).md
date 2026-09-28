_The archive says one thing, the disk another. Who is right? v tells you._

## Sintesi rapida
`v` (verify) checks all the files, by hashes, against the filesystem.

## Uso poweruser
- `-ssd` multithread (SSD/NVMe, not spinning drives); `-tX` limit to X threads
- `-until Y` check the version Y
- `-find` / `-replace` path-rework (find and replace)
- `-verbose` show distinct errors; `-debug` show a lot of info
- `-output x.txt` (alias `-out`) put the errors in x.txt

## Lo spiegone
Dispatched to `verify(true)`.

## Esempi dal mondo reale
Last version, then line by line errors
```
zpaqfranz v z:\1.zpaq
zpaqfranz v z:\1.zpaq -verbose
```
2nd version
```
zpaqfranz v z:\1.zpaq -until 2
```
Remake the path
```
zpaqfranz v z:\1.zpaq -find c:\dropbox -replace z:\knb
```
1st version, multithread
```
zpaqfranz v z:\1.zpaq -until 1 -ssd
```
