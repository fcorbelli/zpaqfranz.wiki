_The good old DOS `pause`, with a timeout. Everywhere._

## Sintesi rapida
`pause` waits for a key from stdin (like `pause` on DOS), optionally for X seconds only.

## Uso poweruser
- `-n X` wait X seconds, then proceed
- `-pakka` write less
- `-silent` write way less
- `-find x` wait for key x
- `-comment y` change the prompt

## Lo spiegone
Dispatched as command `0` to `pause()`.

## Esempi dal mondo reale
Wait for any key
```
zpaqfranz pause
```
Wait for the z key
```
zpaqfranz pause -find z
```
Wait 5 seconds (or a key), small output, then no output at all
```
zpaqfranz pause -n 5 -pakka
zpaqfranz pause -n 5 -pakka -silent
```
In Italian
```
zpaqfranz pause -comment "Premi un tasto" -terse
```
