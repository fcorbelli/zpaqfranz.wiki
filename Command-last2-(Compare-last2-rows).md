_Two hashes, one on each line, at the end of a log. Are they equal? last2 knows._

## Sintesi rapida
`last2` compares the last 2 rows of a text file (hash, filename). Usually row n-1 is the md5sum of the remote copy, the last row the local one.

## Uso poweruser
- `-big` writes the result in big ASCII letters (easy to spot in a log).

## Lo spiegone
Dispatched as command `^` to `last2()`. Typical flow: `a ... -checktxt` writes the MD5 of the archive, a remote md5sum is appended to the same text file, then `last2` compares them.

## Esempi dal mondo reale
The whole flow, as in the integrated help
```
zpaqfranz a z:\1.zpaq *.bat -checktxt -noeta >z:\l.txt
zpaqfranz last2 z:\r.txt -big
```
Compare md5 hashes
```
zpaqfranz last2 c:\stor\confronto.txt -big
```
