_Change the lock without moving the house. Single archive only, no multipart._

## Sintesi rapida
`password` changes, adds or removes the password of a single (not multipart) archive, writing a new archive.

## Uso poweruser
- `-key X` the current password
- `-key2 X` the new password
- `-force` overwrite the output if it exists
- `-space` do not check for free space
- Without `-key2` the new password is asked with a prompt, **only from a terminal** (65.5): if stdin is redirected (pipe, `</dev/null`, NUL) the command stops with exit code 2. From a script, use `-key2`.
- At the prompt `.` means "remove the password"; `-key2 .` on the command line is a literal password made of a dot.

## Lo spiegone
Dispatched as command `6` to `setpassword()`. The new archive is written in a new file (the source is only read). An output name without a folder is created in the current folder (65.5: before the writability test was done in the root of the filesystem).

## Esempi dal mondo reale
Change password from X to Y
```
zpaqfranz password z:\x.zpaq z:\y.zpaq -key X -key2 Y
```
Add password X to a NON encrypted archive
```
zpaqfranz password z:\nocrypt.zpaq z:\yescrypt.zpaq -key2 X
```
Remove password X
```
zpaqfranz password z:\crypt.zpaq z:\nocrypt.zpaq -key X
```
