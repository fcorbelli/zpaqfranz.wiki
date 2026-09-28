_How many "all OK" in the logs? You expected 3._

## Sintesi rapida
`count` counts strings inside files (just like grep), and checks the number against the expected one.

## Uso poweruser
Parameters: the files (wildcards allowed), the expected count, the string (optional).

## Lo spiegone
Dispatched as command `[` to `count()`.

## Esempi dal mondo reale
I expect 3 "all OK" in the logfiles
```
zpaqfranz count z:\*.txt 3 "all OK"
```
I expect 10 (default string)
```
zpaqfranz count z:\*.txt 10
```
