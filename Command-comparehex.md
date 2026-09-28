_Two log files, one hex hash in each. Same hash? For scripts._

## Sintesi rapida
`comparehex` compares the hex substrings (ex. a hash) that follow a given text in two files.

## Uso poweruser
Parameters, in order: first text file, second text file, the string to be searched ("haystack"), the expected length of the hash.

## Lo spiegone
Dispatched as command `?` to `comparehex()`.

## Esempi dal mondo reale
Compare the GLOBAL SHA256 written in two logs
```
zpaqfranz comparehex z:\1.txt z:\2.txt "GLOBAL SHA256:" 64
```
